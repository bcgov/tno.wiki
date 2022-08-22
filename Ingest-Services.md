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

Newspaper ingestion diverges from the other ingestion services (Syndication, Capture, Clip) in that those data sources are essentially self-published. This means that there is a 1:1 relationship between the data source and a syndication feed (BiV, The Narwal, Castanet etc.) The same goes for a Capture data source, which streams data from a single URL and a Clip data source which extracts clips from a single Capture file.

In contrast, newspapers can have a Many:1 relationship with a publisher. For example, the Blacks News Group publishes content for the following papers and many more:

* Alberni Valley News
* Parksville Qualicum Beach News
* Mission City Record

In this case, the publisher will upload many XML files to a specific directory throughout the day. Each file can contain news articles from any number of publications, so maintaining the 1:1 relationship between a publication and a data source would involve some convoluted file parsing. Out of the following news sources:

* The Globe and Mail
* Blacks News Group
* Star Metro
* Post Media

Only the Globe and Mail is self-published in the sense mentioned above. Jorel handles this situation by recognizing the publisher, rather than the publication, as the data source. I (Stuart) have produced a proof of concept for newspaper ingestion that follows this approach. The main inconsistency between this and the approach taken in the MMIA solution is that there is currently no way to relate a news item to a publication other than through the data source.


