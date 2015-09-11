## module: µMessage
The uMessage module is responsive for the creation of a unicorn message formatted and ready to be send over redis. The message that we send is a lot more than just the data that you wrap in it; it actually contains a lot more.

A message is actually nothing more than a serialised object with a lot of meta data and of course your arguments and data. Since the unicorn expects the same data from each and every service,broker or whatever; we decided that the best way to accomplish this was not to craft anything by hand, but create a system to take care of this for us.

Lets take a look at the message object first.
```json
{
    "ack": 0,
    "type": "NORMAL/SERVICE/BROADCAST",
    "msgpid": 12345,
    "mesgID": "",
    "timestamp": 1234567890,
    "serviceID": "service_name",
    "respondChannel": "private_channel",
    "trackingChain": [
        {"service" : "broker_1234", "timestamp":1234567890},
        {"service" : "math_5678", "timestamp":1234567891}
    ],
    "request" : {
        "service": "math",
        "function": "multiply"
    },
    "data": {
        "this":"is",
        "the":"data",
        "that":"you",
        "send":"to",
        "your":"service"
    },
    "error": {
        "errorID": 0,
        "message": ""
    }
}
```

What we find the object should be quite clear upon a first look. If it's not then we failed in creating a simple micro-service platform. But to make it even more clear we will take you through the key's in the object step by step.

**ack**  
This is the acknowledge that will be set by the broker the moment a package is processed and forwarded.
Default the value is 0 

**type**  
This is the type of the message, unicorn supports 3 kinds of messages at the moment. The default is NORMAL.
*  **NORMAL** - This is a normal message, it's send by a client, proxied by the broker and delivered to a service.
*  **SERVICE** - This is a special message that is send to the master thread of a service. It is for internal use; for example 'status' and 'alive' messages use this format.
*  **BROADCAST** - This is a service message delivered to services and brokers at the same time.

**msgpid**  
This is the pid of the client that send the message.

**mesgID**  
A unique id, used to identify the message.

**timestamp**  
The time the message was send.

**serviceID**  
The id of the service or client that send the message.

**respondChannel**  
The channel where the answer needs to be send on, this channel is only used once, and closed after the message is received.

**trackingChain, service, timestamp**  
An object that is extended every time a message passes a hop like a broker or service.

**request, service, function**  
The actual service that we are calling, and the function within that service that we are calling.

**data**  
Your data/arguments that are send to a service, and also the place where your result is stored when the message comes back.

**error, errorID, message**  
This pretty much explains itself, the error if something goes wrong.

### Validation
uMessage also uses validation on the message. We are using the 'Joy' module to handle that part for us. 
The data part is handled as a standard object. So anything that can be serialised is valid as your data.

### How to use µMessage?
create a message
```javascript
var message = unicorn.msg.create('testService', process.pid);
```


setData
```javascript
var message = unicorn.msg.setData(message, {"value" : 2});
```


setRequest
```javascript
var message = unicorn.msg.setRequest(message, {"service": "math", "function" : "multiply"});
```


setType
```javascript
var message = unicorn.msg.setType(message, "BROADCAST");
```


getData
```javascript
var data = unicorn.msg.getData(message);
```


getRequest
```javascript
var request = unicorn.msg.getRequest(message);
```


verify
```javascript
var msg = unicorn.msg.verify(message);
```