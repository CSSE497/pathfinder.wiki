# Authentication

In order to use our service, a developer needs to do the following:

1. Navigate to [http://pathfinder.io](http://pathfinder.io).
2. Register a new account with Pathfinder
3. Create an application and receive an application key

# Authorization

All SDK commands are authenticated on the "cluster" level. That is, every cluster mints access tokens that needs to be sent as an "Authorization" header on each read or write request. These keys are returned by the service when the cluster is created and can be reacquired using the application key. The access tokens expire after 2 hours. Refresh tokens may be sent with the access tokens that can be used to refresh the access token without requiring the application key.


## Application Key

Every application starts with one default cluster in which all other containers, vehicles and commodities must reside. When the developer registers the application, he is assigned an "application key". The application key acts as the private key for the default cluster.

![Authentication diagram](https://raw.githubusercontent.com/CSSE497/pathfinder/gh-pages/images/authN.jpg)

## Authentication key format

Cluster authentication keys and application authentication keys will be implemented as JWTs as described in [RFC7519](https://tools.ietf.org/html/rfc7519). The JWTs will be signed by a private pathfinder key but not encrypted.

