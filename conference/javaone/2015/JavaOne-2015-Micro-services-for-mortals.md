# Micro services for mortals

## Italian food analogy
* Before SOA: Spaghetti
* SOA: Lasagna
* After SOA: Macaroni, or ravioli ?!?

* Netflix architectural view
  * Looks like Megan cheese?
    A fine italian dish, with lots of cheese and cream

## Origins

### A response to adjust software architecture to an evolving spectrum
It addresses business agility through technology
* Usage of cloud-based infra and services
* DevOps
* Need to scale up the number of people/teams
* client-side revolution both in technologies annd devices

### Microservices are about business agility
They are like SOA, but **only** the good parts
* What happened to SOA? The idea may have been good, but
  * it became a vendor infested lock-in massacre
  * complicating good advice into giant middleware, ESB's and appliances
* Question: are vendors out there, lurking in the shadows ...
* Micro services are **NEVER** intended for reuse
  * Microservice are designed to be **totally** independent
  * The best thing is to throw it away
  * Maybe copy initially and never look back!

### Which pill do you take?
* Blue pill:
  * Blissful ignorance
  * Hey since everyone seems to be tweeting about micro-services, this must be cool?
  * Hey, even Martin Fowler is blogging about is
  * BTW: this seems to be a killer way to introduce product `XXX` to my customer
* Red pill:
  * Painful truths of realist
  * Where do we defy the laws of IT physics?
    * It's about distributed computing, which is still **very hard**
    * It's about asynchronous programming models, which are **hard to grab**
  * It has a number of gotcha's, too ...
    * Forget synchronous programming models
    * Forget enterprise domain model
    * Forget ACID transactions
    * Forget relational integrity

### Mortal combat players
#### Monoliths
* Has a negative connation
* Not all microservices apps are bad
* What do you call an application that everyone wants to interface with, but was not designed to do so
  A monolith or a successful application?

#### Monoliths are bad when
* Lots of technical debt build up
* Become hard to change without breaking stuff
* QA and test cycles take lots of time
* There is heavy internal coupling
* They become married with their technical stack

#### Monolith to microservices 'strangling' pitfalls:
* Initial investment
  * Outer architecture
  * DevOps must be in place
* Data Strategy
  * Multiple micro services cannot share and/or update the same data
  * Preferably use separate data stores for each service
* Rethink all interfaces
  * Monolithic are generally synchronous and likely chatty
  * Microservices are aynchronous may not be chatty
* Service communication
  * User interface facing: mostly REST
  * between services (fan-out)
    * protobu, thrif, zeromq, MQTT
    * is REST fast enough to massive fan-out
  * Maybe both synchronous and asynchronous
* Avoid the re-use traps (!!!)

### Conway's Law (1968)
Organizations which design systems ... are constrained to produce designs which
are copies of the communcation structures of these organizations.

Hence: when business changes, the changes should change with it!

### Design for failure
Dependent services may be unavailable or too slow to respond:
* Minimize human intervention
  * Failure happens all the time
  * Fail fast, to prevent cascading
* Horizontal clustering to the rescue (multiple services)
* Resilience patterns to the rescue:
  * CircuitBreaker, Bulkhead, Caching, Retry, Messaging, ...

### Take aways
* Essence of microservices is about
  * Modularity
  * Separation of concerns
  * Single responsibility principle
  * It addresses business agility through technology
* These are not bad things!
* But
  * Everything comes at the price
  * Aligning the organization is hard
  * Don't listen to one vendor's story, all they care about is locking you in
  * Have a rational thought process trump the hype!
* And we are not all NetFlix and Amazon.
