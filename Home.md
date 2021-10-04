# Today's News Online (TNO)

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![contributions welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg?style=flat)](https://github.com/bcgov/tno/issues)
[![Lifecycle:Experimental](https://img.shields.io/badge/Lifecycle-Experimental-339999)](https://github.com/bcgov/tno/wiki)
[![Maintained](https://img.shields.io/badge/Maintained%3F-yes-green.svg)](https://github.com/bcgov/tno/wiki)

[![Forks](https://img.shields.io/github/forks/bcgov/tno.svg)](https://github.com/bcgov/tno/network/members)
[![Stars](https://img.shields.io/github/stars/bcgov/tno.svg)](https://github.com/bcgov/tno/stargazers)
[![Wachters](https://img.shields.io/github/watchers/bcgov/tno.svg)](https://github.com/bcgov/tno/watchers)

GCPE’s primary role is to inform the public about government programs, services, policies, and priorities through traditional communication practices and, increasingly, through direct engagement and online services.

One of GCPE’s featured services to clients is Today’s News Online Media Monitoring. Through this application, GCPE tracks breaking news stories in British Columbia, Canada, and around the world that impact our province.

The TNO application provides a variety of key services to senior executives throughout government including near-live issue alerts, morning and evening summary reports, as well as in-depth media analysis of key government initiatives and issues.

The application also provides government staff with direct access to all events held in the Legislature Press Theatre including Dr. Bonnie Henry's weekly press conferences on the COVID-19 outbreak.

Today's News Online (TNO) is a news aggregation system that takes in news sources of varying types and provides a single location for clients to access the data.

## Table of Contents

| Subject | Description |
| -- | -- |
| [Development](https://github.com/bcgov/tno/blob/master/docs/DEVELOPMENT.md) | How to setup your local environment and get developing |
| [Development Environment](/Development) | Dependencies and container management |
| [Application Processes](/Processes) | Solution workflow processes and components |
| [Architecture](/Architecture) | How everything is wired together |
| [DevOps](/DevOps) | Setup and configure environments and pipelines to support automated build, test, and deploy |
| [Security](/Security) | Authentication, membership, design, and network |
| [Environments](/Environments) | Infrastructure to support solution |
| [App: Editor](/App-Editor) | React - Web application to support editors managing the app and content |
| [API: Editor](/API-Editor) | Java - RESTful API to support the editor application |
| [App: Subscriber](/App-Subscriber) | React - Web application to support subscribers viewing and searching content |
| [API: Subscriber](/API-Subscriber) | Java - RESTful API to support the subscriber application |
| [Database](/App-Database) | PostgreSQL - Application data location |
| [Search](/Search) | Elasticsearch - Indexing and searching content |
| [Queue](/Queue) | Kafka - Publisher/Subscriber services |

## Primary Features

The intent of this project is to modernize the TNO platform, redesigning, -re-architecting and rebuilding the TNO system to meet the growing demand and reporting requirements of the system.

> The solution will be design with the following goals; Modern, Containerized, Cloud, Microservice, Secure, Responsive, Scalable, Maintainable, Upgradeable, and Engaging.

![Features](assets/features.png)

