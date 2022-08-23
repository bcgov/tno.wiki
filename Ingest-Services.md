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

A proof of concept for the newspaper ingestion service has been created which helped guide the research into the issue presented here. The POC will be referred to occasionally in this document.

### Special considerations

Newspaper ingestion diverges from the other ingestion services (Syndication, Capture, Clip) in that those data sources are essentially self-published. This means that there is a 1:1 relationship between the data source and a syndication feed (BiV, The Narwal, Castanet etc.) The same goes for a Capture data source, which streams data from a single URL and a Clip data source which extracts clips from a single Capture file.

In contrast, newspapers can have a Many:1 relationship with a publisher. For example, the Blacks News Group publishes content for the following papers and many more:

* Alberni Valley News
* Parksville Qualicum Beach News
* Mission City Record

In this case, the publisher will upload many XML files to a specific directory throughout the day. Each file can contain news articles from any number of publications, so maintaining the 1:1 relationship between a publication and a data source would involve some convoluted file parsing. Out of the following news sources:

* The Globe and Mail
* Star Metro
* Blacks News Group
* Post Media

These will be referred to as the publishers in this document. Only the Globe and Mail is self-published in the sense mentioned above. Jorel handles this situation by recognizing the publisher, rather than the publication, as the data source. I (Stuart) have produced a proof of concept for newspaper ingestion that follows this approach. The main inconsistency between this and the approach taken in the MMIA solution is that there is currently no way to relate a news item to a publication other than through the data source. The content service currently finds the publication using the "source" field of the SourceContent model. This will not currently work for publications that are imported from the sources listed above. Adding a "publication" field to the SourceContent model would at least allow the content service to identify the publication. I'll leave it to Jeremey Foster to hammer out the details.

### File locations and import schedules

The publishers currently upload content to locations on the TNO production server. I have never had access to this location and for the purposes of development relied on example files sent to me by Roberto Correia. In an August 15, 2022, email Roberto proposed this solution to give MMIA timely access to these files:

>"I think we want to avoid asking anything of the providers with respect to tweaks or changes to how we receive the content. It’s not as bad as it used to be but it’s still pretty likely that things will get broken on their end if we start asking for changes.

>I think the easiest solution would be for me to write a simple cron script on Ragu that checks if there are any new Vancouver Sun imports and copies them to somewhere TNO 2.0 can process. I say easiest but there still could be some hoops to jump through to get Ragu to see where TNO 2.0 exists. The main advantage is that it’s not likely to be disruptive to the current prod environment."

In another email, Roberto described the schedule by which these files are ingested:

>"The way it works now the various providers upload their content pretty well whenever although most of it comes in between 10pm -> 6am. Newspaper content at least. Each provider uploads their files to a specific folder and TNO 1.0 monitors those folders. Imports the files as they come in and immediately move them to a processed folder. Once a day that processed folder is cleaned out and those imports are moved into a cold storage location."

This type of schedule is described by MMIA's "continuous" schedule type. Roberto clarified the following in another email:

>"As far as TNO 1.0 is concerned it is assuming that any source could come in at any time. So while in practice certain papers come in late evening, others in the morning, some once a week and still other more sporadically TNO doesn’t care. If it shows up it's ingested ASAP."

The removal of these files as candidates for ingestion, by moving them to the "processed" folder, goes a long way toward preventing the re-processing of content, although MMIA's multi-process architecture might complicate this. Ultimately the newspaper service's duplication detection code should prevent the creation of duplicate content.

### Ingestion formats

Three of the four publishers provide content in XML format. The Globe and Mail and Star Metro use the News Industry Text Format standard (NITF). This provides some generalized standardization of features, although different approaches are taken to where in the document specific data are stored. For example, the Globe and Mail stores the story Id in the "id" attribute of the "pubdata" tag, whereas Star Metro stores it in the "id-string" attribute of the "doc-id" tag. This means that the location the newspaper service extracts the id from needs to be customized by publisher (this has been done in the POC for the service).

Blacks Newsgroup provides documents with the XML extension, but they do not parse as XML. The main issue is that they are missing a single parent element. The POC addressed this 

#### Globe and Mail

![Globe and Mail](assets/globe-and-mail-xml.png)

#### Star Metro

![Star Metro](assets/star-metro-xml.png)

#### Blacks News Group

![Blacks News Group](assets/blacks-news-group-xml.png)

#### Post Media

![Post Media](assets/post-media-fms.png)

### News item formatting



* The Globe and Mail
* Blacks News Group
* Star Metro
* Post Media


### Version management

Times are not recorded, so version can't be calculated based on time.

### File inconsistencies


