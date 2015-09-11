## µBroker
> **Location:** [/core-services/uBroker](https://github.com/unicornjs/unicornjs/tree/master/node_modules/unicorn/core-services/uBroker)  
**Requires:** 
* [/..?](https://github.com/lschans/unicorn)

> **Inherits:** [mThread](mthread)  (TODO)
**Test:** Not completed yet  
**RedisChannels:** broker, brokerinit  

### What does this service do?
Unicorn Broker is an intermediary core-service module which transport a message from a service 
to another service. Since it's not good practice within a micro-service infrastructure to have a single point of failure, or to have awareness of (other)services. We tried to keep the brokers as unaware as possible.

## Types of Messages 
- Normal Messages
- Service Message
- Broadcast Message