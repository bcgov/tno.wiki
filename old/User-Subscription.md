User management is principly provided by Keycloak.
Keycloak is an open-sourced software solution that is offered by the Exchange Lab.
Presently the solution requires a custom Realm within Keycloak so that it can manage users and take advantage of Claim based identity features.
The long-term goal is to migrate to the Shared Realm within the Gold Cluster, however this will require the Exchange Lab to provide all necessary features.

New users have three possible workflows that will provide them access to this solution.
All three require an administrator to either preapprove them, or to review their access request and manually approve them.

## Flowchart

This chart provides a way to visualize how users can gain access to this solution.

![Flowchart](assets/user-subscription.png)
