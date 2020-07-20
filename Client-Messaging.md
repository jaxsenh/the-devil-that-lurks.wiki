#### Send Messages
To send a message to the server from the client requires the calling of the Father function `write`, which takes one PyDatagram as a parameter. All PyDatagrams are stored as functions in `communications/datagrams.py`.

#### Receive Messages
When the client receives a message, the message is sent to the client's Messager and ran through the `mapping` dictionary to see if it exists, and if it is, the function associated with that code number is ran.