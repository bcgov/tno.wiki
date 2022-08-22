There are a number of different types of ingestion services, but they all serve a similar purpose.  
They pull in content (stories, video, audio, blogs, social media) from 3rd parties into this solution.
The general workflow or lifecycle of the ingestion services is to continually scan 3rd parties for new content.
When content is identified a reference is created and a message is pushed to the Kafka event streaming backbone services.
Depending on the type of content that is identified, additional background services are running to perform various actions.
For example there is a Transcription service, and a Natural Language Processing service that can automatically convert audio/video to text, and extract keywords.
Part of the lifecycle requires a generic Content service to identify content that should be sent to Editors.

## Flowchart

Content is either pushed or pulled to the solution from 3rd parties.
As ingest services run they communicate with the solution database for configuration, settings, schedule.
Each service identifies unique content and maintains it's current status.
The status represents it's lifecycle as it exists within the Kafka backbone processes (i.e. Transcription, Natural Language Processing, Indexing).
As content is imported, if it is binary data like audio/video it will be saved to the appropriate configured data location.

![Flowchart](assets/ingest-services.png)

## Shared Data Locations

Data locations provide a way to share storage with different services, pods, and components.

![Shared Data Locations](assets/shared-data-locations.png)

## Newspaper Ingestion

### Special considerations


