Welcome to the micro-services wiki!

# What is a MicroService?
The microservice architectural style is an approach to developing a single application as a suite of small services, each running in its own process and communicating with lightweight mechanisms, often an HTTP resource API. These services are built around business capabilities and independently deployable by fully automated deployment machinery. There is a bare minimum of centralized management of these services, which may be written in different programming languages and use different data storage technologies.
- Martin Fowler

# The Twelve Design Principles
I. Service should be driven by business outcome.
* Encapsulates a core business process for the consumers	
* Consumers are not aware of the backend processes and integrations
II. Services must a return a valid response except for timeouts.
* Exceptions should not be passes as-is to consumers
III. Services must be autonomous
* Work with existing applications, yet segregate service from rest of the application dependancies at run time. 
IV. Service Discovery and Documentation
* Use a service registry for registering and querying service instances
* Use a service discovery method to discover the service one would like to consume
* Service endpoints should not be hardcoded in the applications, it would limit the failover or scale up.
V. Event Sourcing
* Cross business domain business capabilities should be designed as an aggregate of decomposed services.
* Every participating service should update only a single aggregate.
* Event Queues can be used for maintaining transactional integrity between aggregates and services.
VI. Quality of Service
VII. Security
VIII. Fault tolerance
IX. Service Monitoring and Failure triage
X. Central logging and Service call traceability
XI. 
XII.

# The Twelve Factors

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