#  myFrame 
has consructor and paint method
in the constructor we generate the buttons 
## buttons
1. open- which open game from csv file
2. save - which save the game into csv file
3. my- which generate new mylayer and add it to the game
4. fruit- which generate new fruit and add it to game
5. start- which start the automatic system to eat all possible fruits and pacmans and reach all points avialble
6. manual- to start manual game

in the paint method we going throughout all the arraylists of pacmans fruits ghosts and boxes
and paint them on the screen
# Map
*class Map has multiple methods:
## Methods:
1. pixels2gps which convert pixels to gps by using the Distribute a segment with a given ratio (חלוקת קטע ביחס נתון) 
2. gps2pixels which convert gps to pixels using same technique
3. distance which return the distance
4.togame which convert ArrayList into game

# Thread
thread class has main method run, which containing the following commands,Among other things
## Play 
play robot is initalized and start to work in thread class,
play robot have main commmand "rotate" which moving myPlayer by given angleg,
and also getBoard method which return the new locations of all items
## Azimuth
azimuth method get angle of moving direction from the mouse lisner in the main function myFrame
