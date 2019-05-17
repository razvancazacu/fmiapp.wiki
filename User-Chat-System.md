# 16 May
Some commands implemented such as: 
 - /pm and port number to send a private message to an logged user

# 18 May

# User Chat System 
Chat System can be used with following syntax:

- module->[receiver name->]message
- Receiver name is present only on some modules;

## Modules are the following: 

all

Send a message to everyone connected to the server;

g

Send a message only to the group the user is assigned;

w

Send a message to a specific user. receiver name needs to be used here

### Examples of commands: 
 - all->Anybody here?
 - g->Any homeworks for tomorrow?
 - w->John->How are you today>

### Exceptions
Typing an incomplete command will return "Incomplete Command" message.

Trying to send a private message to somebody not logged on a server will return "User not Found" message.