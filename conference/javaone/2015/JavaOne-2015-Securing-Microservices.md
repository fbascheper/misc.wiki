# You’ve Got Microservices: Now Secure Them

## Key points
* Distributed services, rather than monolith
* Best practice: **ONE** functional are per service
* No sneaky backdoors, everything through:
  * API's
  * Messaging services
* No specific technology

## Architectural patterns
* HTTP Client
* Load Balancer
* Applications (n-fold)
  * App Service X
  * Cache
  * Database

## New authentication standards: a service
* Authentication service just like all the oterh services
* Distributed fault tolerant
* Scalable

### Examples:
* Storm path
* Auth0
* KeyCloak: FOSS authentication service
  * Authentication service
    * Safely stores passwords
    * Two factor authentication
    * Customizable flows
    * Single sign on
  * Auth tokens are created by keycloak
  * Auth tokens are passed along by the services

### Client adapter
Client libraries
* Provided
  * JavaEE
  * Stpring
  * JavaScript
  * NodeJS
  * Native mobile
    * Android
    * iOS
* Identity brokering:
  * Other OpenID
  * SAML
  * Third party
    * GitHub
    * Google
    * Facebook
    * Twitter
