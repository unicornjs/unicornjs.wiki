## µnicorn module: µTalk

µTalk is on charge to publish a message from a service and wait until it has a respond. 

It will create a message and will publish this message on the 'broker' channel and wait until it has a respond. If in a X period of time it doesn't has a respond it will publish the message again.

Once it has the respond it will pass the answer to the worker who require this service and unsubscribe in Redis.

### Methods

```javascript

init(service, pid);

listen(channel, callback);

sendAnswer(message, data);

sendMessage(service, pid, data, request, callback);

sendServiceMessage(msg);
```