# Architecture

TNO has been designed with a modern containerized, microservice architecture.
This will enable future incremental enhancements, while remaining independently maintainable.
Cloud based architecture ensures both horizontal and vertical scalability, while also enabling cross platform connectivity and transferability.

Another goal of the TNO solution is to limit or eliminate vendor lock-in.
Features have been designed and built with opensource and industry leading libraries, tools, languages, and services.

Each component is designed with the SOLID principles to ensure independent lifecycle, maintainability, configurability, and extendability.

> The TNO architecture has not yet been fully designed or implemented.

## Diagram

The following diagram provides a high-level overview of the integrated components, services, infrastructure and workflow that is required to support the TNO solution.

![Architecture](assets/architecture.png)

| Component            | Description                                                                                                                                    |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Web App Editor       | Web application to support editors and administrators of TNO                                                                                   |
| Web App Subscriber   | Web application to support subscribers search and view content                                                                                 |
| Membership           | Maintain and provide membership management and secure authentication                                                                           |
| API - Editor         | RESTful API to support the editor web application                                                                                              |
| API - Subscriber     | RESTful API to support the subscriber application                                                                                              |
| DAL                  | Data Access Layer provides a secure and consistent process for accessing data across the various components                                    |
| File Shares          | Video and audio content is stored in a number of different locations based on its lifecycle                                                    |
| Media Services       | Video and audio content is uploaded and streamed through cloud based media services to enable scalable and high performant user experiences    |
| Content Ingesters    | Different types of content are ingested by producers into the TNO solution                                                                     |
| File Share Ingesters | Audio and video content is picked up once it has been pushed to files shares and ingested into the TNO solution                                |
| Queue                | All content is added to the queue so that it can be automatically processed by consumer process (i.e. transcription, NLP, Search)              |
| Transcriber Services | Video and audio content is transcribed so that the raw text can be processed for searching                                                     |
| NLP Services         | Natural Language Processing services parse text content and generate metadata which makes it indexable and searchable                          |
| Search               | Content metadata is indexed and provides realtime performant search based on configurable filters                                              |
| App Data             | All 3rd party content is stored within TNO so that it can be searched and viewed by subscribers                                                |
| Report Generators    | Continuously running services generate automated reports based on filters and schedule                                                         |
| Alert Generators     | Continuously running services generate automated alerts based on filters and schedule                                                          |
| Email Service        | Both reports and alerts generate emails that are sent to subscribers                                                                           |
| Archive/Clean        | Automate and maintain license agreements by archiving and purging content from TNO through configuration                                       |
| Monitor              | Provide analysis and insight into ingested content and subscriber activities to enable accurate and efficient reactive and proactive decisions |
