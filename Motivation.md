## The Ugly Truth about Microservices

Microservices have become a trend in the software development world. They tout the following benefits:
* Independent scalability
* Improved fault isolation
* Faster deployment cycles

However, microservices have been misused in the industry, leading to slow and unreliable products.
* Long network call chains
* Difficult end-to-end testing
* Deployment challenges
* Difficult to execute transactions
* Duplicate code

Existing DI frameworks are entirely focused on stateless architectures, to support microservice development. AutoBlade aims to change that.

## AutoBlade offers a new model

Bring the highly efficient entity component system (ECS) used in video games...into all practical applications.

**Separate your business logic into two domains:**
* A monolith "state machine" that manages your data and core business rules at lightning speed
* Microservices that utilize your state machine to make safe transactional updates

This helps you avoid making database updates through individual microservices, then making chains of calls to those microservices from a transaction/orchestrator. Your entire data model is controlled by a single repository. AutoBlade hydrates the data model from your data source (or initializes a new data model). This data hydration automatically prepares services scoped to each entity for use.

Hydration can be lazy, meaning you only pull the data you need to perform a data transition. Your business rule services request for data, and AutoBlade will fulfill that on the fly. It provides tools to help you cache data if you need. In a similar manner, AutoBlade generates snapshots of your state and you can tell AutoBlade how to serialize it. On top of that, it will only flush what you changed. AutoBlade can be integrated with databases, web sockets, API calls, and other data channels.

## Not a request-response model

AutoBlade does not receive requests. Instead it makes requests to retrieve and update data. If you are still writing an API, you just need to import your AutoBlade code into your service. You can use the root of the service to get started. Finally, you can use AutoBlade on the front end or back end. It is not designed for one or the other - it is an enhancement to Java and Google Dagger's compile-time dependency injection capabilities.

## Excellent performance

AutoBlade makes you app snappy and unbelievably fast because it is entirely compile-time. AutoBlade turns your meaningful, clean code into a fully compiled light codebase that can execute your business logic at lightning speed. Zero network overhead. If you still plan to use microservices, take advantage of gRPC and other techniques. 