## module: µConfig
This is the configuration module, in previous POC and test versions of unicorn that have never been released we used to just load from the config.json and pass that stuff around. After a while we noticed that this wasn't always as useful as we hoped it was.

For example, sometimes you add something to the config from a service, or from the shell. Then this is only available in that instance and thread where you'd set it from.

To make the config just a little bit smarter, we decided to create a config object which is passed a config object on start. The init writes/compares this to the config available in redis. Whenever someone updates something in the config, a message is send to each service, and the config will be reloaded so the next time you request something you get fresh settings.

The image below will hopefully explain what we did

![The µnicorn uConfig flow](https://github.com/unicornjs/unicornjs/wiki/images/uConfig-flow.png)

### How to use uConfig
uConfig is automatically loaded within the unicorn object and can be found at
```
unicorn.config
```
When you want to access a value within the config we recommend to get the config and use it afterwards
```
var config = unicorn.config.get();

console.log(config.myValue);
```

When you want to set a value in the config it's best practise to first get the config, modify it and send it back; of course you can just send a new value and it will be merged.. But you know.. best practise.
```
var config = unicorn.config.get();

config.someValue = "myValue";

config = unicorn.config.set(config);

console.log(config.someValue);
```

### Functions
**unicorn.config.get():** Returns config object  
**unicorn.config.getPromise()** Resolves promise with config object  
**unicorn.config.set(config)** Set new config  

So far µConfig; if you think you can do better, We'll be waiting for your PR.