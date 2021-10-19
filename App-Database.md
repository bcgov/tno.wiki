The TNO solution has several data sources and data storage locations.
To support the configuration and web applications there is a relational PostgreSQL database.
This database provides tables to structure and manage editor, subscriber, and administrator features within the Editor and Subscriber web applications.

In addition to the relational database, there is also a non-relational database used for indexing and searching content, and a non-relational queue used for storing the body of content.

> The database has not yet been designed but the following tables represent some early concepts.

| Table       | Description                                                   |
| ----------- | ------------------------------------------------------------- |
| Users       | User account information                                      |
| Roles       | User roles                                                    |
| Claims      | User access privileges                                        |
| Accounts    | User account management                                       |
| Reports     | Automated report configuration                                |
| Alerts      | Automated alert configuration                                 |
| DataSources | Configuration details for ingesting 3rd party content         |
| Filters     | Configurable options to search for content                    |
| Tags        | Provide a way to identify content so that it can be organized |
| Preferences | User preference configuration options                         |
| Components  | Web page component configuration                              |

## Audit Columns

All tables will have the following common auditing columns.

| Column      | Type        | Required | Description                                                      |
| ----------- | ----------- | -------- | ---------------------------------------------------------------- |
| CreatedById | uuid        | \*       | Loose foreign key reference to User, or blank guid for non-User. |
| CreatedBy   | varchar(50) | \*       | Username to identify the source.                                 |
| CreatedOn   | datetime    | \*       | Date and time when created.                                      |
| UpdatedById | uuid        | \*       | Loose foreign key reference to User, or blank guid for non-User. |
| UpdatedBy   | varchar(50) | \*       | Username to identify the source.                                 |
| UpdatedOn   | datetime    | \*       | Date and time when updated.                                      |

## Data Sources

Manage the various data sources being imported into TNO.

![Data Sources](assets/erd-data-sources.png)

| Column      | Type          | Required     | Description                                                      |
| ----------- | ------------- | ------------ | ---------------------------------------------------------------- |
| Id          | int           | PK, Sequence |                                                                  |
| Name        | varchar(50)   | \*, Unique   |                                                                  |
| Abbr        | varchar(10)   | \*, Unique   |                                                                  |
| Description | varchar(2000) |              |                                                                  |
| IsEnabled   | boolean       | \*           |                                                                  |
| TypeId      | int           | \*, FK       |                                                                  |
| LicenseId   | int           | \*, FK       |                                                                  |
| TTL         | int           | \*           | Number of days before content is purged. "`0`" represents never. |
| LastRanOn   | datetime      |              | Date and time when the process was last run successfully.        |
| ScheduleId  | int           | \*, FK       |                                                                  |
| Topic       | varchar(50)   | \*           | The Kafka Topic this data source will be push to.                |

## Data Source Types

Identify the type of data source [RSS, ATOM, Newspaper, Radio News, Talk Radio, Regional, AV Archive, CC News, TV News, Today's Edition, Transcript, CP News, Scrum, Webcast]

| Column      | Type          | Required     | Description |
| ----------- | ------------- | ------------ | ----------- |
| Id          | int           | PK, Sequence |             |
| Name        | varchar(50)   | \*, Unique   |             |
| Description | varchar(2000) |              |             |
| IsEnabled   | boolean       | \*           |             |

## Licenses

Manage the different types of licenses.

| Column      | Type          | Required     | Description                                                        |
| ----------- | ------------- | ------------ | ------------------------------------------------------------------ |
| Id          | int           | PK, Sequence |                                                                    |
| Name        | varchar(50)   | \*, Unique   |                                                                    |
| Description | varchar(2000) |              |                                                                    |
| IsEnabled   | boolean       | \*           |                                                                    |
| TTL         | int           | \*           | Number of days before content is purged. "`0`" represents forever. |

## Schedules

Manage the different types of schedules and when processes are run (and how often).
A process will run as often as the schedule allows.
Each time the processes runs it will connect to the configuration to determine whether it should still run.

| Column            | Type          | Required     | Description                                                                                                                                                             |
| ----------------- | ------------- | ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Id                | int           | PK, Sequence |                                                                                                                                                                         |
| Name              | varchar(50)   | \*, Unique   |                                                                                                                                                                         |
| Description       | varchar(2000) |              |                                                                                                                                                                         |
| IsEnabled         | boolean       | \*           |                                                                                                                                                                         |
| DelayMilliseconds | int           | \*           | Number of milliseconds before the process attempts to run again.                                                                                                        |
| RunAt             | datetime      |              | The time of day to begin running. "`null`" is used when the schedule is continuous                                                                                      |
| Repeat            | int           | \*           | Number of times to run before waiting for next `RunAt`. "`0`" is used for continuous running.                                                                           |
| RunOnWeekDays     | int           | \*           | Which weekdays to run on. [0=N/A, 1=Sunday, 2=Monday, 4=Tuesday, 8=Wednesday, 16=Thursday, 32=Friday, 64=Saturday]                                                      |
| RunOnMonth        | int           | \*           | Which month to run on. [0=N/A, 1=January, 2=February, 4=March, 8=April, 16=May, 32=June, 64=July, 128=August, 256=September, 512=October, 1024=November, 2048=December] |
| DayOfMonth        | int           | \*           | Which day of the month to run on. "`0`" means this setting is not applicable.                                                                                           |

## Syndication Sources

Manage the different types of syndication sources.

| Column       | Type          | Required     | Description                                   |
| ------------ | ------------- | ------------ | --------------------------------------------- |
| Id           | int           | PK, Sequence |                                               |
| Name         | varchar(50)   | \*, Unique   |                                               |
| Description  | varchar(2000) |              |                                               |
| IsEnabled    | boolean       | \*           |                                               |
| URL          | varchar(250)  | \*           |                                               |
| TypeId       | int           | \*           | The type of syndication feed. [0=RSS, 1=ATOM] |
| DataSourceId | int           | \*, FK       |                                               |
