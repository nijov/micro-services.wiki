Welcome to the micro-services wiki!

# What is a MicroService?
The microservice architectural style is an approach to developing a single application as a suite of small services, each running in its own process and communicating with lightweight mechanisms, often an HTTP resource API. These services are built around business capabilities and independently deployable by fully automated deployment machinery. There is a bare minimum of centralized management of these services, which may be written in different programming languages and use different data storage technologies.
- Martin Fowler

# The Twelve Design Principles
I. Service should be driven by business outcome.
* Encapsulates a single business process for the consumers.
* Consumers are not aware of the behind the scene complexities and integrations.

II. Services must a return a valid response except for timeouts.
* Services must return a valid and programmatically interpretable response to success and failure cases.
* Exceptions should not be passed as-is to consumers

III. Services must be autonomous
* Work with existing applications, yet segregate service from rest of the application dependencies at run time. 

IV. Service Discovery and Documentation
* Use a service registry for registering and querying service instances.
* Use a API gateway for routing the services.
* Use a service discovery method to discover the service one would like to consume.
* Service endpoints should not be hardcoded in the applications, it would limit the failover or scale up.

V. Event Sourcing
* Cross business domain business capabilities should be designed as an aggregate of decomposed services.
* Every participating service should update only single aggregate.
* Event Queues can be used for maintaining transactional integrity between aggregates and services.

VI. Quality of Service
* Services must follow the enterprise level quality of service standards.
* Ensure consistency across the business units on quality of service standards.

VII. Security
* Establish a key management solution for managing and distribution of private keys.
* Use a key/token based authentication for single sign on, avoid password based as much as possible.
* Follow the corporate security guideline - Data Entitlements, Network ring fencing, Coding Guidelines.
* Allow the container level automated scanning.

VIII. Fault tolerance
* Single service failure must not bring down the entire application
* Both service provides and consumers should have a way of handling unavailability of services.

IX. Service Monitoring and Failure triage
* Tool based service monitoring for availability and performance.
* Ability to detect failures based scenarios defined at quality of service level and application defined levels

X. Service call traceability
* Ability to trace the data objects and services through the lifecycle of the transaction or a business process execution.
* Maintain uniform data model definition for new services to make tracing easier.

XI. Central logging and Analytics
* Have a service level minimum log format so that a tool based analysis is possible.
* Allow service owners to analyze logs using tool based visualization and queries
* Ability to create dynamic queries and visualizations on the fly. 

XII. Micro Service Cluster
* Multiple services based on criticality can be grouped as a cluster to reduce deployment complexity.
* Each cluster can have different level of scaling and fault tolerance levels depending on the criticality.

# The Twelve Factors for Micro Service Deployment

I. Codebase
* One codebase tracked in revision control, many deploys

II. Dependencies
* Explicitly declare and isolate dependencies

III. Config
* Store config in the environment

IV. Backing services
* Treat backing services as attached resources

V. Build, release, run
* Strictly separate build and run stages

VI. Processes
* Execute the app as one or more stateless processes

VII. Port binding
* Export services via port binding

VIII. Concurrency
* Scale out via the process model

IX. Disposability
* Maximize robustness with fast startup and graceful shutdown

X. Dev/prod parity
* Keep development, staging, and production as similar as possible

XI. Logs
* Treat logs as event streams

XII. Admin processes
* Run admin/management tasks as one-off processes