_***Socket.io !== websocket implementation.** socket.io client won't be able to connect to a websocket server and visaversa. Socket.io uses websocket as transport but adds metadata to each packet(type, namespace, ack 등...)_


**Socket.IO is a JavaScript library for real-time web applications (RTAs).**

_some accolades: most powerful JavaScript frameworks on GitHub, and most depended-upon NPM (Node Package Manager) module. Socket.IO also has a huge community, which means finding help is quite easy_

So, RTAs are things like messaging apps, collaborative apps~like google docs, push notifications, etc... apps that run and react immediately with the user. 

In olden days it was hard work writing and running RTAs because you had to constantly poll the server, but then websockets became the workaround--leaving the connection open.

OPEN = real time, two-way data flow between client and server



the socket connection is like a pipe between the server and client that stays open and each socket is a connection within the pipe... The user doesn't have to request info, in other words, the server acts like a pubsub to the clients. Clients aren't making ajax requests, the server just emits and clients listen.

WebSocket provides full-duplex comm channels over a single TCP connection. Like HTTP, it's located in layer 7(application) of the [OSI](https://github.com/401-advanced-javascript-aimurphy/seattle-javascript-401n13/wiki/OSI) model, and relies on TCP, which is in layer 4(transport). It also works on HTTP ports 80 and 443. It is NOT HTTP, and uses the HTTP Upgrade header to change from HTTP to WebSocket protocol.

sources:

[socket.io docs](https://socket.io/docs/)
* [client](https://socket.io/docs/client-api)
* [server](https://socket.io/docs/server-api)
* [client tool](https://amritb.github.io/socketio-client-tool/)

[websocket on wikipaediea](https://en.wikipedia.org/wiki/WebSocket)

[tutorials point: socket.io](https://www.tutorialspoint.com/socket.io/socket.io_environment.htm)

[educba: websocket vs socket.io](https://www.educba.com/websocket-vs-socket-io/)