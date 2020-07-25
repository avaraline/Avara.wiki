Avara communicates via "UDP Packets" that may contain 1 or more "Command Packets".  It can be confusing but the code uses the word packet interchangeably to describe both concepts.  But think of a UDP Packet as the vessel that carries the commands (Command Packets).  And the Command Packets are the messages back and forth between all of the clients that communicate everything about what's happening in the game.

Here's a simple illustration of a UDP Packet.

| UDP Packet Structure |
| -------------------- |
| UDP Packet Header    |
| Command Packet 1     |
| Command Packet 2 (optional) |
| ...                  |
| Command Packet N     |
