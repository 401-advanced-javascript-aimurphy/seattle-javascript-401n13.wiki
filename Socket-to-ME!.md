**Socket.IO is a JavaScript library for real-time web applications (RTAs).**

_some accolades: most powerful JavaScript frameworks on GitHub, and most depended-upon NPM (Node Package Manager) module. Socket.IO also has a huge community, which means finding help is quite easy_

So, RTAs are things like messaging apps, collaborative apps~like google docs, push notifications, etc... apps that run and react immediately with the user. 

In olden days it was hard work writing and running RTAs because you had to constantly poll the server, but then websockets became the workaround--leaving the connection open.

OPEN = real time, two-way data flow between client and server

Server acts like a pubsub to the clients. Clients aren't making ajax requests, the server just emits and clients listen.

the socket connection is like a pipe between the server and client that stays open and each socket is a connection within the pipe...