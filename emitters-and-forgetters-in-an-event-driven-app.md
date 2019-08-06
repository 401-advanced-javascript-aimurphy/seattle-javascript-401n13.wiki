Every time you click a button or press a key while interacting with a webpage, you've just executed an event. Events trigger functions that can cause the interface to change or react to the user.

major players:

* event handlers: callback functions that are triggered when the event happens

*main loop that listens for events and calls on the appropriate event handlers

Tools

node.js has a cool module that has done some of the event coding for you: eventemitter

the evenetemitter class is accessed through the events module so you'll need to setup the dependency:

```
const EventEmitter = require('events').EventEmitter;
const myEventEmitter = new EventEmitter;
```


 asynchronous event-driven architecture where emitter objects emit events that cause listener objects to be called. 

Purpose to avoid issues of complexity and collision


an event emitter object emits its event 
the event listener object then calls all listeners linked to that event
all functions attached to the event are synchronously called. 

to go async, use setImmediate() or process.nextTick()

sources

[meduim: nodjs event emitter explained](https://medium.com/technoetics/node-js-event-emitter-explained-d4f7fd141a1a)
[alligator.io: event-driven programming](https://alligator.io/nodejs/event-driven-programming/)