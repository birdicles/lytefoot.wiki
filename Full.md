* Only durable storage is the Event Queue
* All other storage is derived from the queue and can be re-derived at any time
* Every write action is a fire-and-forget event
* Clients sit with their ear to the pipe waiting for data changes to propagate. 

Sample Application Cycle:  User Registers

1. Client captures user name, address, etc.. 
1. Client fires event to the server asynchronously.  that is, the client does not wait for confirmation that server processed the message, only that it was accepted for processing.
1. Server accepts msg and inserts into queue
1. The msg broker distributes the msg to subscribe listeners, one of which is the "User Profile Service".
1. User profile service reads the registration event and writes it to some sort of storage (mongo seems appropriate, but it can be any storage the service wants and can always be recreated by reprocessing the queue)
1. Once persistence is complete, the User Profile Service fires a change event across a websocket to any clients listening for changes on this user.
1. Meanwhile client has been, still is, and continues to listen to the server for updates, quite possibly, listens to many services.  One of which will certainly be the user profile service since it was displaying a registration page to begin with. 
1. The client captures the change event from the registration service and display confirmation to the user.

Another view of it: Registered user loads their profile page

1. Client opens a socket to the User Profile Service for the given user, begins listening for changes.
1. Server wires up an in memory store for this user
1. Store initializes itself by loaded data from the service's persistent storage (ie - makes a mongo query)
1. Store emits a change event across the wire once the data is loaded from mongo
1. Client reads the profile info and renders it
1. Client continues to listen for changes in case someone else updates the profile info.


