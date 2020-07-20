# Client Messaging
#### Send Messages
To send a message to the server from the client requires the calling of the Father function `write`, which takes one PyDatagram as a parameter. All PyDatagrams are stored as functions in `communications/datagrams.py`.

#### Receive Messages
When the client receives a message, the message is sent to the client's Messager and ran through the `mapping` dictionary to see if it exists, and if it is, the function associated with that code number is ran.

# Server Messaging
#### Send Messages
To send a message to a client from the server, you have two options. You can ask a Game (`objects/game.py`) to send it to one of its players or you can use a function in the Messager to send the message.

Using a Game to send the message allows you to target specific players. Currently Games has the following message functions: `message_player(PyDatagram, Local ID)`, `message_all_players(PyDatagram)`, and `message_killer(PyDatagram)`. If the player is in a game, this is the preferred way to message them.

Using the Messager to message players simply requires the calling of the function `send_message(Player ID, PyDatagram)`.

#### Receive Messages
Upon the server receving a message, the message is sent to the server's Messager and ran through the `mapping` dictionary to see if it exists. If it is, the function associated with that code number is ran.