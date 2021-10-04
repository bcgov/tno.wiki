# Processes

Today's News Online (TNO) is a news aggregation system that takes in news sources of varying types and provides a single location for clients to access the data.
Provides a variety of key services to senior executives throughout government including near-live issue alerts, morning and evening summary reports, as well as in-depth media analysis of key government initiatives and issues.

## Flowchart

TNO aggregates news content from a variety of sources, organizes, and filters it to generate automated real time reports and alerts. Subscribers have a single location they can view all their news content.

![Processes](assets/processes-v2.png)

### Inputs

There are various ingestion services. Some are passively listening for pushed content (files uploaded to a share), while others are actively and constantly making requests to 3rd party sources for new content.

Editors are also able to manually add and published content.

Each service is a Kafka Producer which ensures all content events are pushed into the queue.

| Service             | Description |
| ------------------- | ----------- |
| API Listener        |             |
| API Requester       |             |
| Web Reader          |             |
| Recorder - Stream   |             |
| Recorder - TV       |             |
| Recorder = Radio    |             |
| File Share Listener |             |
| Editor App          |             |

### Workflow Activities

| Activity                | Description |
| ----------------------- | ----------- |
| Store on File Share     |             |
| Upload to Media Service |             |
| Queue                   |             |
| Transcribe              |             |
| NLP Process             |             |
| Index                   |             |
| Store Content           |             |

### Automation

| Service       | Description |
| ------------- | ----------- |
| Reports       |             |
| Alerts        |             |
| Archive/Clean |             |

### Outputs

| Feature | Description |
| ------- | ----------- |
| Search  |             |
| Content |             |
| Reports |             |
| Alerts  |             |
| Monitor |             |

## Administrative

| Feature                 | Description |
| ----------------------- | ----------- |
| User Management         |             |
| Report Management       |             |
| Alert Management        |             |
| Subscription Management |             |
