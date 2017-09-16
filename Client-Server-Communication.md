# `AbstractServer`
The AbstractServer class implements default methods that a server should have.  

### `protected Map<SelectionKey, ClientSession> clientMap`
The instance variable clientMap is protected so that classes that extend AbstractServer can access the map.  The map contains a key value which is the java.nio.channels.SelectionKey which is important for sending and receiving messages to/from clients.  The entry in the map is a ClientSession.

### `protected Selector selector`
The selector instance variable is used to determine which SelectionKey is ready to read/write/connect to. Note that the Selector class is imported from: java.nio.channels.Selector

### `public void start()`
The start method starts the server.  Once the server is started, the server will connect/send/receive messages/requests to or from clients.

### `public void stop()`
The stop method stops the server.  Once the server is stopped, the server will no longer connect to clients.  However, the server will continue to send/receive messages to and from clients that are already connected.

### `public void disconnectAllClients()`
The disconnectAllClients method implies stop() but the server will no longer send/messages to and from any clients.

### `public void isRunning()`
The isRunning method returns the current status of the server.  Returns true if the server was successfully started.  Returns false if the server hasn’t been started or was successfully stopped.

### `public List<ClientSessions> getClients()`
The getClients method returns a List of ClientSessions.  Note that the getClients method constructs the list of clients from the clientMap.

### `public void handleTask(Task t)`
The default implementation of handleTask simply executes the Task that was passed into this method.  If a different behavior is desired from this method, this class should be extended then this method can be overwritten.

### `protected SlectionKey accept(SelectionKey k)`
The accept method accepts a client connection request, creates a new ClientSession, then calls clientConnected() on the newly created ClientSession. Note: Although this method has the permissions to be overwritten, it may be better to overwrite the clientConnected method instead.

### `protected void clientConnected(ClientSession c, SelectionKey k)`
The clientConnected method adds a new entry into the clientMap.

### `protected void clientDisconnected(ClientSession c, SelectionKey k)`
The clientDisconnected method removes a ClientSession from the clientMap.  



# `Server`
The Server class extends AbstractServer but does not overwrite any methods inherited from AbstractServer. 

### `Server(InetSocketAddress address)`
Creates a new Server that will listen for incoming messages on the InetSocketAddress passed into this constructor.

### `Server(int port)`
Creates a new Server that will listen for incoming messages on the port number passed into this constructor. Note that this constructor creates an InetSocketAddress that will be used to call Server(InetSocketAddress).  




# `ClientSession`
The ClientSession class implements methods to assist communication between a Server and a Client.  

### `private AbstractServer server`
Some methods require a reference to the server such as AbstractServer.clientDisconnected().  This instance variable provides the “missing link” between a server and a client.
 
### `private SelectionKey key`
The key is important for reading/writing to channel.

### `ClientSession(SelectionKey key, AbstractServer server)`
Creates a new ClientSession with the passed in SelectionKey / AbstractServer.

### `private void receive()`
The receive method constructs a new Task through the TaskFactory from the bytes received from the client.  This method then calls server.handleTask() with the newly created task as the parameter.

### `public void send(Task t)`
The send method constructs a byte Array by calling t.toByteArray().  After the byte array is constructed, the bytes are then “sent” to the client by writing the bytes to the SocketChannel (associated with the SelectionKey passed into the constructor).

### `public void disconnect()`
The disconnect method disconnects the SocketChannel by calling SocketChannel.close().  Then calls server.clientDisconnected().  Note that when a client is disconnected, they will not be reconnected until the send a connection request to the server.  After calling disconnect on an instance of this class, that instance will no longer be able to communicate to the client.

### `public boolean isConnected()`
The isConnected method returns true if the SocketChannel is able to be written to or read from.  Otherwise returns false.

### `public String toString()`
The toString method returns a String formatted as “IP address:listening port”. For example, a client whose IP address is ‘192.168.0.0’ and is listening for the server on port #6026, the toString method would return “192.168.0.0:6026”

### `public int hashCode()`
The hashCode method returns an integer uniquely representing an instance of this class.  This method calls toString().hashCode().  



# `AbstractClient`
The AbstractClient class implements default methods that a client should have.
 
### `protected SocketChannel channel`
The SocketChannel that represents the connection to the server.

### `public void connectToServer(InetSocketAddress address)`
Creates a connection to a server with the associated InetSocketAddress.  Note that calling this method will disconnect the current channel (if it is not null) and then overwrite the channel with a new SocketChannel.

### `public void connectToServer(String address, int port)`
Creates a connection to a server with the associated address and port number.  Note that this method creates a InetSocketAddress and then calls connectToServer(InetSocketAddress). Thus this method provides the same behavior as connectToServer(InetSocketAddress).

### `public boolean isConnected()`
Returns true if the channel is not null and is open.  Otherwise, returns false.

### `public void startReceiving()`
The startReceiving method will make the client listen to the server that it is connected to.

### `public void stopReceiving()`
The stopReceiving method will essentially cause the client to ignore messages received from the server.

### `public void disconnectFromServer()`
The disconnectFromServer method will close the SocketChannel (channel).  After a call to this method is made, all communications between the server and an instance of this class will cease.

### `public void sendToServer(Task t)`
The send method constructs a byte Array by calling t.toByteArray().  After the byte array is constructed, the bytes are then “sent” to the server by writing the bytes to the SocketChannel (channel) created via the call to connectToServer().

### `protected void receive()`
The receive method constructs a new Task through the TaskFactory from the bytes received from the client.  This method then calls server.handleTask() with the newly created task as the parameter.

### `protected void handleTask(Task t)`
The default implementation of handleTask simply executes the Task that was passed into this method.  If a different behavior is desired from this method, this class should be extended then this method can be overwritten.  



# `Client`
The Client class extends AbstractClient but does not overwrite any methods inherited from AbstractClient.
 
### `public Client()`
Creates a new instance of Client.

### `public Client(InetSocketAddress address)`
Creates a new instance of client and connects the Client to a Server with the associated InetSocketAddress.  Note that this is equivalent to: `Client c = new Client(); c.connectToServer(address);`

### `public Client(String address, int port)`
Creates a new instance of client and connects the Client to a Server with the associated address and port number.  Note that this is equivalent to: `Client c = new Client(); c.connectToServer(address, port);`  


# `Task`
Implements the Runnable Interface. The Task class provides a framework to allow for adaptive communications between: Client → Server → Client.  This class should be extended for different communications types.  Each Task class should implement a unique static “TaskCode” for reconstructing the Tasks between messages.  Note that not all Tasks will require the run method to be implemented, but they might it just depends on the desired functionality from your Task.  Note that extensions of this class should include a constructor that constructs the Task from a DataInputStream.  See the example below for how to create such a constructor.

### `int getTaskCode()`
By default, this class returns -1.  However, extensions of this class should return a unique static integer.

### `byte[] toByteArray()`
By default, this class returns a byte[] representing the integer -1.  Extensions of this class should include all the bytes necessary to reconstruct this object after it is sent.

### `String toString()`
By default, this method returns “-1”.  Your implementation may vary.

### `void run()`
The default run method simply returns from the method.  Your implementation may vary.


## EXAMPLE 1:
This example shows how an extension of this class might be implemented.  

	public class MoveTask extends Task {
		public static int taskCode = 100;
		private int xPosition;
		private int yPosition;
		private String gamePieceIdentifier;
	
		public MoveTask() {
			super();
			xPosition = -1;
			yPosition = -1;
			gamePieceIdentifier = null;
		}
	
		public void setXPosition(int x) {
			this.xPosition = x;
		}
	
		public void setYPostion(int y) {
			this.yPostion = y;
		}
	
		public void setGamePieceIdentifier(GamePiece gp) {
			this.gamePieceIdentifier = gp.getID();
		}
	
		public int getTaskCode() {
			return taskCode;
		}
	
		public String toString() {
			return "X: " + xPosition + "   Y: " + yPosition;
		}
	
		public void run() {
			// singleton patterns will come in handy :)
			BoardGame b = BoardGame.getInstance();
				
			GamePiece gp = b.getGamePiece(this.gamePieceIdentifier);
				
			gp.move(this.xPosition,this.yPosition);
		}
	
		// Example of how to implement toByteArray()
		public byte[] toByteArray() {
			byte[] marshalledBytes = null;
				
			ByteArrayOutputStream baOutputStream = new ByteArrayOutputStream();
			DataOutputStream dout =
					new DataOutputStream(new BufferedOutputStream(baOutputStream));
		
			dout.writeInt(taskCode);  // Write the TaskCode first
			dout.writeInt(xPosition); // Write numerical values
			dout.writeInt(yPosition); // Write numerical values
				
			// get the byte[] from the String representing the game piece
			byte[] identifierBytes = this.gamePieceIdentifier.getBytes();
			// get the length of the byte[] above
			int elementLength = identifierBytes.length;
			// write the length of the byte[]
			dout.writeInt(elementLength);
			// write all of the bytes in the byte[]
			dout.write(identifierBytes);
		
			// Flush dout to ensure all the bytes are written
			dout.flush();
		
			// Convert written bytes to a byte[]
			marshalledBytes = baOutputStream.toByteArray();
		
			// Close the ByteArrayOutputStream
			baOutputStream.close();
			// Close the DataOutputSteam
			dout.close();
		
			// Return the byte[] representing this task
			return marshalledBytes;
		}
	
		// Example of how to implement a constructor with DataInputStream
		public MoveTask(DataInputStream din) {
			this();
		
			/* assume this is done already */
			// int someTaskCode = din.readInt() 
		
			this.xPosition = din.readInt(); // Note that xPosition was written before yPosition
			this.yPosition = din.readInt();
		
			// Note that the length of the byte[] was written before the byte[]
			// in toByteArray()
			int elementLength = din.readInt();
			// create the byte[]
			byte[] identifierBytes = new byte[identifierLength];
			// reads all bytes up to identifierBytes.length
			din.readFully(identifierBytes);
			// recreate the string from the bytes		
			this.gamePieceIdentifier = new String(identifierBytes);
		
			/* let the caller close the DataInputStream */
			// din.close()
		}

	} 



## `TaskFactory`
The TaskFactory class follows a singleton design pattern.  This class primarily used for creating and reconstructing Tasks to be sent between the server and clients.

### `private TaskFactory instance`
The singleton instance of TaskFactory.

### `private TaskFactory()`
Private TaskFactory constructor to ensure that only one instance of TaskFactory exists in the JVM.

### `public TaskFactory getInstance()`
Returns the single instance of TaskFactory.

### `public Task createTask(int taskCode)`
Returns a newly created Task with the associated taskCode.

### `public Task createTaskFromBytes(byte[] b)`
Returns a newly created Task reconstructed from the byte[] b.
