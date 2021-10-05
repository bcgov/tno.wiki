# Editor Application

This is a React web application that provides editors a way to create, publish, update, and review content. Administrators can create, manage, automated reports and alerts. Administrators can manage user subscriptions and content licensing agreements.

This is the primary internal access point of the TNO solution and is focused on supporting the external subscriber application.

Access to this web application requires authentication through the Membership layer, which uses Keycloak.

The web application connects to TNO data through the Editor RESTful API.
The web application is not bundled with the Subscriber Web Application so that it can be independently maintained and enhanced without impacting subscribers.

> The Editor web application has not yet been designed, but will provide similar functionality as the existing external Otis application.
