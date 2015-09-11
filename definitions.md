## Definition list

### System
System refers to the complete unicorn infrastructure. A unicorn infrastructure consists out of servers, brokers, services, clients and a message bus.

### Service
A service is a small single purpose piece of code/logic that is not aware of the rest of the services in framework. Unicorn provides the base to run those services; unicorn also has an auto spawning mechanism, and uses threading to harden a service.

### Client
A unicorn client is a piece of logic or code that is or isn't part of a project. The client has the ability to send a message to the unicorn system and receive answer from a service.

### Server
A server is either physical or virtual and provides an operating system for unicorn to run on. 

### Message bus
A message bus is a transport mechanism for packages send by services and clients. Unicorn uses Redis as message bus, and uses the pub/sub functionality for transport.

### Master
A master is the initial process for a service, the master does not contain any service logic; The master listens on the message bus and sends packages over IPC to workers. The master keeps track of the number of workers and keeps them sane and alive. The master does handle service messages. 

### Worker
A worker is a thread spawned by a master process. A worker contains the service logic and processes the requests from the clients.

### Balancer
A balancer distributes packages over either services or workers. Unicorn knows three types of balancing. Random, Round Robin, and load aware.

### Config
An object containing the configuration for the unicorn system. The configuration comes from a json file on start of the system and is then loaded into Redis. The rest of the services uses the realtime config from Redis.

### Message
A serialised object formatted to the unicorn specification. A message is used by system to communicate between services, brokers and clients.

### Service message
A message that is send between brokers and/or services and/or the uniKorn shell. Service messages contain instructions for services to gather information, liveness, and status information.

### Shared data
Data shared in Redis that can be exchanged between services. Shared data is stored in Redis in a scoped form. Services of the same type can get and set data within their scope.

### Spawn
The startup of a service or worker.

### Service balancer
A balancer specially made to balance messages between services. Brokers make use of the service balancer.

### Thread balancer
A balancer specially made to balance IPC messages between workers. Masters make use of the thread balancer.

### Shell
A command line interface specially designed to manage a unicorn system.

### Broker
A special service that takes care of the distribution of messages between clients and services.