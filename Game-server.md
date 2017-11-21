The game server actually executes a game.

The architecture attempts to take as much burden as possible from the game implementation.

[![architecture scheme](https://rawgit.com/wiki/ZeusWPI/MOZAIC/images/gameserver.png)](https://rawgit.com/wiki/ZeusWPI/MOZAIC/images/gameserver.svg)


## Client Controller

The client controller is responsible for handling a single client connection. It implements the client-server protocol, and tries to handle all requests that do not involve the actual game on its own (an example of this would be a ping message).

Bot commands will be passed on to the game implementation. For this, it keeps a handle to a message channel (see Game section).

Each client controller has a control channel which can be used to control it. The game implementation will use this to send messages back to the bots.

The client controller is responsible for logging client input - this is the only component that has access to the entire input stream.

The majority of games will be able to use the default protocol, which will be implemented by the default MOZAIC client and a default client controller. When a game wishes to use a more elaborate/specific protocol, it will have to implement both these components itself - which is of course possible, while the game can still benefit from the surrounding MOZAIC components.


## Game

This is the actual game code (the game 'engine').

The game implementation functions by processing a stream of messages of the form `{ client_id, message }`. These messages are produced by the client controllers, and signal bot commands, client disconnects, ...  It can communicate back to its clients by using the client controller control channels, which it holds a handle to.

While playing, the game produces a log that can be replayed in the game's visualizer. When the game finishes, it yields it result, which will get stored along with the game and client logs by the filer.

