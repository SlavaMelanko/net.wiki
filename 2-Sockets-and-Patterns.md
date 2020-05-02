## what zmq does for you
- delivers blobs of data (messages) to nodes, quickly and efficiently
- automatically reconnects to peers as they come and go
- queues messages at both sender and receiver
- limits these queues to guard them out of memory
- handles socket errors
- does all i/o in background threads (input and output queues)
- uses lock-free techniques for talking between nodes

## zmq patterns
- request-reply, which connects a set of clients to a set of services
  this is a remote procedure call and task distribution patterm
- pub-sub, which connects a set of publishers to a set of sunscribers
  this is a data distribution pattern
- pipleline, which connects nodes in a fan-out/-in pattern that can have multiple steps and loops
  this is a parallel task distribution and collection pattern
- exclusive pair, which connects two sockets exclusively
  this is a pattern for connection two threads in a process

## zmq messages
  - zmq message is length-specified binary data
  - supports multipart messages, that sends or receives a list of frames as a single on-the-wire message
  - frames (also called "message parts") are the basic wire format

## multithreading with zmq

> we do not need mutexes, locks, or any other form of inter-thread communication except messages sent across zmq sockets

zmq uses native os threads
  * `+` you do not need to learn any new threading api
  * `+` zmq threads map cleanly to your os
  * `-` not always portable 

rules to write happy multithreading code with zmq
- isolate data privately within its thread and never share data in multiple threads, except zmq context which is threadsafe
- stay away from the classic concurrency mechanisms like as mutexes, critical sections, semaphores, etc
- create one zmq context at the start of your process, and pass that to all threads that you want to connect via _inproc_ sockets
- do not share zmq sockets between threads, they are not threadsafe
- do not use or close sockets except in the thread that created them

## high-water mark
zmq uses the concept of hwm (high-water mark) to define the capacity of its internal pipes

in zmq v3.x hwm is set to 1,000 by default

when your socket reaches its hwm, it will either block or drop data depending on the socket type

pub and router sockets will drop data if they reach their hwm, while others will block

lastly, the hwms are not exact (the real buffer size may be much lower, as little as half)