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
## make_messeges
Gets a list of all the sockets who need to make messages to and thir moves, list of all the players, list of all the bullets, list of all the walls, and the Leaderboard object. It runs on every sprite in all the list and on every text sprite in Leaderboard, it converts them into Orientation objects, pickle.dumps them and make a message containing evrything and the socket the message was made for. It does that for every socket in rlist.
## player_quit
Gets a list of all the connected client socket, a list of all the players and the client socket who quit. It disconnect the socket and update the disconection in both lists.
## sending
Gets a list of all the client sockets and their moves. It calls the make_messeges function, then it send the messages to all the client sockets who need to send to. If theres a problem in sending the message print it via logging error.
## colisions
Get hte game object. It moves all the bullets first. Then it cheks for every colition between bullets and players. Bullet which gets outside the screen borders get deleted. If a player gets hit by a bullets it give the bullet owner a point and calls the teleport function for the player who go hit.
## gamerun
main game loop, check for all players movement by calling the get_from_clients function. Then it runs on all the players and moves and rotate them by their movement. It create bullets if a player press to fire. It calls the colisions function. Then it delays 15 milliseconds and reduces the game_time by 1. If game time equal to 0 