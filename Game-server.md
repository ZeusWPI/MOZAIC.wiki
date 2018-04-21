The game server actually executes a game.

The architecture attempts to take as much burden as possible from the game implementation.

[![architecture scheme](https://rawgit.com/wiki/ZeusWPI/MOZAIC/images/gameserver.png)](https://rawgit.com/wiki/ZeusWPI/MOZAIC/images/gameserver.svg)


## Client Controller

The client controller is responsible for handling a single client connection. It implements the client-server protocol, and tries to handle all requests that do not involve the actual game on its own (an example of this would be a ping message).

Bot commands will be passed on to the game implementation. For this, it keeps a handle to a message channel (see Game section).

## Notes that should be structured still

### Request / Response model
https://github.com/ZeusWPI/MOZAIC/issues/156#issuecomment-383290919
Allright, mini-RFC!

Firstly, let's summarize the problem:
A straightforward requirement for implementing games is waiting for player input. Often we want to constrain how long we wait for this input. This is all not that difficult, but problems start to arise when players don't respect their time limit, or when the network has a sudden delay, resulting in a message that arrives after its time-out expires. We want to avoid that such a stray message is interpreted as the next message that is expected (e.g. the commands for the next turn). This problem is resolved by annotating each command with an identification token, such as a turn number, to verify a messages 'identity'. Of course, this is an ad-hoc solution and does not generalize well.

So, as I see it, the actual problem is identifying arriving messages as specific messages as something that we were waiting for. I think the most elegant way to solve this would be a "message/response"-protocol, in which messages are exchanged freely between client and server, annotated with an unique message number (note that this number is different from a sequence number, as the latter does not have to be deterministic). One can then send a response to one of these 'message'-messages by sending a 'response'-message with the same message number. When a response is received, the implementation checks the validity of the response (did we request this response, did it arrive timely, did the right player answer), and if all is well, it is passed on to the game implementation.
This way, each message implicitly serves as a 'synchronisation point', by offering a 'synchronisation token' in the form of the message number. Whether this synchronisation point is actually used is entirely up to the library user. This means that responding to a message is entirely optional.

As for a programming interface, there would be an interface for sending messages to players, yielding the message identification token. This identification token can then be used for, well, identifying responses, which can then in turn be used to implement e.g. a turn lock in which each player should send a command each turn.

Expanding on that simple example of a turn-based game:

    Each turn, the game server announces the start of the turn to all players.
    This announcement can carry all new information that players should know about (the new game state).
    This announcement serves as 'synchronisation point' for that turn, and players send 'response'-messages for that synchronisation point containing their actions.

The main advantage of this approach is that there is no distinction between messages that need an answer, and messages that don't. This way, one can implement a protocol as an enumeration of all valid messages (be it requests like in the turn-based example, random info messages, log entries, ...). When receiving a message, the implementator can switch on the decoded result and handle the message appropriately. When receiving a response, the implementator already knows the expected format of the response (because he knows what he requested), and can decode the message without having to switch (and have to reject all other options).
Each client controller has a control channel which can be used to control it. The game implementation will use this to send messages back to the bots.

The client controller is responsible for logging client input - this is the only component that has access to the entire input stream.

The majority of games will be able to use the default protocol, which will be implemented by the default MOZAIC client and a default client controller. When a game wishes to use a more elaborate/specific protocol, it will have to implement both these components itself - which is of course possible, while the game can still benefit from the surrounding MOZAIC components.


## Game

This is the actual game code (the game 'engine').

The game implementation functions by processing a stream of messages of the form `{ client_id, message }`. These messages are produced by the client controllers, and signal bot commands, client disconnects, ...  It can communicate back to its clients by using the client controller control channels, which it holds a handle to.

While playing, the game produces a log that can be replayed in the game's visualizer. When the game finishes, it yields it result, which will get stored along with the game and client logs by the filer.

