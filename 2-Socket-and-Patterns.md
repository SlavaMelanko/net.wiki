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