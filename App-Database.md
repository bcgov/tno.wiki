# Application Database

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
