the client side.

# **class client**:

## **__init__**:

### create the client socket and connect to the server. create the screen display.

## **game_run**:

### main game loop, send and get the information from the game server.

## **built_all**:

### gets a list of pickled objects.
### convert all objects in list to sprites that can print on screen, then prints all sprites on screen. uses class Demo_print to convert all object to ### sprites.

## **Demo_print**:

### a class inside class client. only have init function witch gets: position, size, angle, color and name. and create a sprite from what he gets, and ### a text sprite of the name.

## **mov**:

### save the mouse position, mouse input and keyboard input. and return all of them.

## **close**:

### close the client. close the socket. end the code run.

# **Orientation**:
## class witch its only purpose is because all the objects of the game_obj that the game_server send are Orientations. so need to have the same class ## in client to use them.