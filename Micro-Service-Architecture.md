Welcome to the micro-services wiki!

# What is a MicroService?
The microservice architectural style is an approach to developing a single application as a suite of small services, each running in its own process and communicating with lightweight mechanisms, often an HTTP resource API. These services are built around business capabilities and independently deployable by fully automated deployment machinery. There is a bare minimum of centralized management of these services, which may be written in different programming languages and use different data storage technologies.
- Martin Fowler

# 12 Design Principles
1) Service should be driven by business outcome.
* Encapsulates a core business process for the consumers	
* Consumers are not aware of the backend processes and integrations
2) Services must a return a valid response except for timeouts.
* Exceptions should not be passes as-is to consumers
3) Services must be autonomous
* Work with existing applications, yet segregate service from rest of the application dependancies at run time. 
4) Service Discovery and Documentation
* Use a service registry for registering and querying service instances
* Use a service discovery method to discover the service one would like to consume
* Service endpoints should not be hardcoded in the applications, it would limit the failover or scale up.
5) Event Sourcing
* Cross business domain business capabilities should be designed as an aggregate of decomposed services.
* Every participating service should update only a single aggregate.
* Event Queues can be used for maintaining transactional integrity between aggregates and services.
6) Quality of Service
7) Security
8) Fault tolerance
9) Service Monitoring and Failure triage
10) Central logging and Service call traceability
11)
12)
