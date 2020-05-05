1. req socket sends an empty delimiter frame in front of the message data

   req sockets are synchronous, talk to one peer at a time (send one request and wait for one reply)

2. rep socket reads and saves all identity frames up to including the empty delimiter, then passes the following frame or frames to the caller

   reqp sockets are synchronous and talk to one peer at a time

3. dealer socket is oblivious to the reply envelope and handles it like any multipart message

   dealer sockets are asynchronous

   they distribute sent messages among all connections, and fair-queue received messages from all connections

4. router socket is oblivious to the reply envelope, like dealer

   routers are asynchronous

   it creates identities for its connections, and passes these identities to the caller as a first frame in any received message

   conversely, when the caller sends a message, it uses the first message frame as an identity to look up the connection to send to