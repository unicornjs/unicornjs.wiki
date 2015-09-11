## Writing a unicorn service
Unicorn knows two types of services, the core-services and your own services. Core-services are provided by unicorn; core services are there to make the whole system work. Your own services are there to build your framework on top of unicorn.

We recommend to create a unicorn-services folder in the root folder of your project. Copy the template service from the unicorn module's template folder into your unicorn-modules folder; rename it to the name you want to give to your service. And you are set to go.

Inside your module folder you will find test.js and index.js, not so hard to guess what they are used for. Lets take a look inside the index.js file 

### Include unicorn
```javascript
var unicorn = {};
module.exports = function(unicornInject) {
    unicorn = unicornInject;

}
```

### Active event
```javascript
var unicorn = {};
module.exports = function(unicornInject) {
    unicorn = unicornInject;

    unicorn.on('active', function(){
        /*
        This function is executed when the service receives the service command active.
        You should write the logic to active your service here 
         */
        
        console.log('I am active now');
    });
}
```

### Maintenance event
```javascript
var unicorn = {};
module.exports = function(unicornInject) {
    unicorn = unicornInject;

    unicorn.on('maintenance', function(){
        /*
         This function is executed when the service receives the service command maintenance.
         You should write the logic to pause your service here 
         */
        console.log('I am in maintenance mode now');
    });
}
```

### Message event

This function differs a bit, there is a 3rd argument that provides the name of the function in your service that it will respond to. 
```javascript
var unicorn = {};
module.exports = function(unicornInject) {
    unicorn = unicornInject;

    unicorn.on('message', function(message, respond){
        /*
         This function is executed when the service receives a message from a client.
         You should manipulate the data in the message, and respond with a message.

         */

        console.log('I received a message');
        respond(message);
    }, /* 'myFunction' */);
}
```

### Message sync event
```javascript
var unicorn = {};
module.exports = function(unicornInject) {
    unicorn = unicornInject;

    unicorn.on('messageSync', function(message, respond){
        /*
         This function is executed when the service receives a message from a client.
         The difference is that all these functions are executed sync.
         You can give a weight to the function to manipulate the execution order
         You should manipulate the data in the message, and respond with a message
         */
        
        console.log('I received a message sync');
        respond(message);
    }/* ,int weight */);
}
```

### Ready event
```javascript
var unicorn = {};
module.exports = function(unicornInject) {
    unicorn = unicornInject;

    unicorn.on('ready', function(){
        /*
        This function executes when the unicorn is ready and done loading. 
        You should add your one time execution code here
         */
        console.log('I am started');
    });
}
```

### Stop event
```javascript
var unicorn = {};
module.exports = function(unicornInject) {
    unicorn = unicornInject;

    unicorn.on('stop', function(){
        /*
        This function is triggered when the service receives a stop signal. 
        Do all you need to do to exit gracefully here
         */
        console.log('I am started');
    });
}
```

### Exit event
```javascript
var unicorn = {};
module.exports = function(unicornInject) {
    unicorn = unicornInject;
    
    unicorn.on('exit', function(){
        /*
        process.exit function for your threads, this triggers when the threads receive an exit command
         */
        console.log('Good bye');
    });
};
```



### When writing a service for unicornJS there are a few things you need to know and understand.
* Services are modules that get the unicorn injected
* Services work as much event driven as we could get it for you
* Services respond to message, modify the message, and return that same message
* Service run threaded, *code outside the unicorn functions will be executed as much as we spawn threads*
* Services run as small standalone applications
* Services don't share variables and scopes
* Services can call other services
* Unicorn services are awesome




### Good practise and things to take into consideration
* Write services that are 'unaware of other services'
* Write a test before you write your code
* Make use of unicorn functions such as, activate, stop, maintenance, etc this will make your app communicate with the platform
* Expose 'debug' functionality to the shell 
