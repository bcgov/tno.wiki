# The User Subscription Process

This section describes the user authentication strategy employed by the existing TNO system and the authentication requirements for the TNO rewrite. It also covers the authentication technologies available in Keycloak and how these could meet the contractual requirements.

## Acronyms

The table below contains a list of common acronyms used in connection with Keycloak/SSO.

| Acronym | Description |
|---------|-------------|
|OIDC IDP | OpenID Connect Identity Provider|
|OCP-SSO | Open Shift Container Platform Single SignOn|
|IDIM | Provincial Identity Information Management|
|CLP | Common Logon Page|

## The current system's user base

A simple analysis of the current user base gives some context for discussing how these users can be migrated to the new system and how their unique needs might be met using existing Keycloak standards.

The table below lists the number of users associated with each email domain. The domains listed give a sense of the geographical and organizational scope of the user base and how many users of each organization have access to the system. There are currently 532 records in the user table:

| Domain | User Count |
|--------|------------|
|gov.bc.ca| 449|
|leg.bc.ca| 14|
|Translink.ca| 11|
|Phsa.ca| 3|
|Bchousing.org| 2|
|Bcogc.ca| 2|
|Fnha.ca| 2|
|Bchydro.com| 1|
|Bclc.com| 1|
|Bctransit.com| 1|
|opcc.bc.ca| 1|
|Ticorp.ca| 1|
|Sfu.ca| 1|
|Bcldb.com| 1|
|Mac.com| 1|
|Victoriachamber.ca| 1|
|Gov.ab.ca| 1|
|Aglg.ca| 1|
|partnershipsbc.ca| 1|
|Trustee.bc.ca| 1|
|Rcybc.ca| 1|
|bcombudsperson.ca| 1|
|Oipc.bc.ca| 1|
|elections.bc.ca| 1|
|infrastructurebc.com| 1|
|bcuc.com| 1|
|interiorhealth.ca| 1|
|northernhealth.ca| 1|
|Viha.ca| 1|
|Vca.ca| 1|
|Fraserhealth.ca| 1|

Two things to note about these domains:

* A user can only have a gov.bc.ca email address if they are a government employee or contractor.
* Any user with a gov.bc.ca email address will have an associated idir account, although it may not be active.
