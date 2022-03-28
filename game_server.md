The server which run the base game to the clients.
# class server
## __init__
Create the server socket. All the needed lists and its dictionary.
## print_client_sockets:
Gets list of all connected client sockets and print them via logging debug.
## newclient
Gets the current socket who joined, the client sockets list, and a list of all players. Connects the new client to the server, create a player for the client, connects the two together and update the new client in the server lists.
## client_mesege
Gets the current socket to resive a message from. It resive the socket massage and return it. If there is a problem with the resiving it print an error message via logging and return a "quit" value.
## get_from_clients
Gets the rlist and the list of all the players. It makes a list- each movement and its maker (the socket who made the movement). Then it run on all the sockets in rlist. If the socket ia a new socket it check if it can add another client by checking if the number of client who can join is greater then 0, if not it calls the newclient function. And if the socket isnt new it calls the client_mesege function, then check if the function returnes "quit" (in which it calls the player_quit function), if not it add the socket and its move to the list.
After it run all the clients it returns the list.