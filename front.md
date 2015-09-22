# ![Top image](https://github.com/unicornjs/unicornjs/wiki/images/title-bar.png)

>During the Dark Ages, when science famously took a back seat to illogical hunches, collections known as bestiaries listed the biological properties and medicinal use of known animals, which at the time included unicorns. It's in these collections that virgins were first described as having great power over the creatures. [Source: mentalfloss.com](http://mentalfloss.com/article/51424/10-magical-facts-about-unicorns)

## What is unicornJS?
UnicornJS is a plugin-microservice framework, written in nodejs. The philosophy behind it is to have a ready to go framework that can be enrolled and scaled within in minutes; without the need of a lot of expertise; and without any single point of failure.

UnicornJS is build on top of Redis, and uses this for almost every part of communication and storage. The reason to use Redis for this is the wide range of features it offers and the fact that it's most cases already installed on servers.

The basic idea of the system is that you use the unicorn to send a message to the frame work, have this message processed by services and receive an answer as soon as possible. The following picture makes this more clear.

![unicorn basics](https://github.com/unicornjs/unicornjs/wiki/images/service-dataflow.png)

As shown in the picture, the message goes over the bus, thru a broker, to the service and takes the shortest route back.

## Is unicornJS stable and ready for production?
**NO IT IS NOT** We don't recommend you use it in production at this moment! We are testing it ourselves and we encourage you test it too on non critical systems. We would also be very happy if you share your test results with us.

## How to get started?
Make sure you have Redis running on the computer you are doing this test on, or on another you can connect to from the computer you are doing this test on.

Create an empty folder on your computer, this will be your project root. Create an index.js, unicorn.js and an empty config.json. Now run `npm init` as you would normally do.

Install unicorn using npm.
```
npm install unicornjs
```

Now open the 3 files you just created in your editor of choice. and add the following code.

**index.js**
```
var config = require('./config.json'),
   unicorn = require('unicornjs').client(config);

unicorn.on('ready', function () {
   unicorn.uTalk.sendMessage('uniTest', process.pid, {"input": 3}, {"service": "uMath", "function": 'multiply'}, function (answer) {
      console.log(answer);
   });
})


```

**unicorn.js**
```
var config = require('./config.json'),
    unicorn = require('unicornjs').system(config);

unicorn.on('ready', function () {
    unicorn.start();
});
```

**config.json**
```
{
  "redis":[
    {"server":"127.0.0.1","port":6379}
  ],
  "cluster":{
    "threads":4,
    "maxThreads":8
  },
  "server":{
    "name":"srv01",
    "address":"0.0.0.0"
  },
  "brokers":{
    "amount":3
  },
  "services":[
    {
      "serviceName":"uMath",
      "type":"coreService",
      "initWait":false,
      "amount":2
    }
  ]
}
```

Save your files and run the unicorn, wait until the comment flood stops and stabilises.
```
node unicorn.js
```

Open a second terminal and run the index.
```
node index.js
```

You should now receive the answer `9` from the uMath service.
```
Client ready
Config channels released
{ value: { answer: 9 } }
```

Congratulations, you just used your first unicorn service.

## But, but, but....
Yes we know, there is a lot to do!! There are a lot of ideas; and are going to make things a lot better.

e.g. You probably think that the service call is a bit long at the moment; so do we. In the future there will be only 2 commands for the client: 'get()' and 'getPromise()'. And there is a lot more like that!! We can name more things that need improvement than you can.

## Like it so far and want to help?
Contact us on github or **#unicornjs** on freenode. 