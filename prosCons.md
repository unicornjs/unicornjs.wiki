## Pro's and Cons of µServices

Using microservices come with a lot of pro's and con's before you start using them you should be aware of this. It will save you a lot stress, trouble and rage. And it will more hours of sleep if you are aware of the cons.

### Pro's (if your implementation is right)
* Fast deployment, continuous integration.
* Easy rollbacks.
* Isolate faults faster, detect bugs faster.
* Huge availability.
* Endless scalability.
* Write in the language you prefer
* No SPOF (Single Point Of Failure)

### Cons
* A little bit of overhead. (serialisation and deserialisation of packages)
* A little more data usage. (The service bus is never idle, think of service packages, ACK's, etc)
* Your objects must be serialisable, e.g. convert dates to strings before sending, and convert them back on arrival.
* Forget about what you've learned so far, and start thinking in services.
* At the moment there aren't many true specialists in the field.
* It's hard to convince your manager of the benefits ;)

Overall, coding in services isn't that hard and doesn't have many real con's. It's mostly a mindset and something to get used too. Remember your first monolithic MVC application, you had to get used to that..? Didn't you.
