`AbstractServer`
The AbstractServer class implements default methods that a server should have.  

`protected Map<SelectionKey, ClientSession> clientMap`
The instance variable clientMap is protected so that classes that extend AbstractServer can access the map.  The map contains a key value which is the java.nio.channels.SelectionKey which is important for sending and receiving messages to/from clients.  The entry in the map is a ClientSession.

`protected Selector selector`
The selector instance variable is used to determine which SelectionKey is ready to read/write/connect to. Note that the Selector class is imported from: java.nio.channels.Selector

`public void start()`
The start method starts the server.  Once the server is started, the server will connect/send/receive messages/requests to or from clients.

`public void stop()`
The stop method stops the server.  Once the server is stopped, the server will no longer connect to clients.  However, the server will continue to send/receive messages to and from clients that are already connected.

`public void disconnectAllClients()`
The disconnectAllClients method implies stop() but the server will no longer send/messages to and from any clients.

`public void isRunning()`
The isRunning method returns the current status of the server.  Returns true if the server was successfully started.  Returns false if the server hasn’t been started or was successfully stopped.

`public List<ClientSessions> getClients()`
The getClients method returns a List of ClientSessions.  Note that the getClients method constructs the list of clients from the clientMap.

`public void handleTask(Task t)`
The default implementation of handleTask simply executes the Task that was passed into this method.  If a different behavior is desired from this method, this class should be extended then this method can be overwritten.

`protected SlectionKey accept(SelectionKey k)`
The accept method accepts a client connection request, creates a new ClientSession, then calls clientConnected() on the newly created ClientSession. Note: Although this method has the permissions to be overwritten, it may be better to overwrite the clientConnected method instead.

`protected void clientConnected(ClientSession c, SelectionKey k)`
The clientConnected method adds a new entry into the clientMap.

`protected void clientDisconnected(ClientSession c, SelectionKey k)`
The clientDisconnected method removes a ClientSession from the clientMap.  
