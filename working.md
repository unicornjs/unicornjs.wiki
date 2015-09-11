## The working of µnicorn

As you might know at this moment, unicornJS is a micro-service platform written in javascript and backed by Redis. The concept is quite clear and simple, instead of building a huge monolithic piece of code with logic all over the place. You write a lot of small applications that all work together to get the job done.

### A few simple steps
1. You start the unicorn.
2. The unicorn starts (master)services.
3. The (master)service starts (worker)threads.
4. The (worker)threads contain your logic and do the job.

Once the platform is up and running you can start using services, so what will happen next.

1. You load the client library in your app.
2. You use the client function almost as you would use a normal function, e.g. Call a service as handler in your HAPI(API) project.
3. The client function creates a message and publishes this on the broker channel.
4. The client opens a unique response/listen channel
5. The broker receives this message and checks if the service is online, if so it will forward your message to the service.
6. The service does the logic and processes your message.
7. The service responds the message on the response channel
8. The client returns you the answer, sends an ACK to the broker and closes the response channel

### Services
![The big picture](https://github.com/unicornjs/unicornjs/wiki/images/big-picture.png)

### So how does it work with multiple brokers and services?
... Add more text here