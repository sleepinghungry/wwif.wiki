# Handy Dandy Guide to Locations and Connections
## Step-by-Step Reference                                                                                                                                         
### To create a new location
1. Type in the game variable:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**game_variable**  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;***game***
   
2. Add the new_location command to it:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;game_variable**.new_location()**  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_game_***.new_location()***

3. Add the name of the location in double quotes:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;game_variable.new_location(**"Name of Location"**)  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*game.new_location(*___"Sidewalk"___*)*

4. Add the description of the location in double quotes (don't forget the comma):  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;game.new_location("Name of Location"**, "Description of the location"**)  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*game.new_location("Sidewalk"*___, "You are outside on a sidewalk.  There is a large glass door to the east."___*)*

5. Store your new location in a variable:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**location_variable =** game.new_location("Name of Location","Description of the location")  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;***sidewalk =*** *game.new_location("Sidewalk", "You are outside on a sidewalk.  There is a large glass door to the east.")*

### To create a new location
1. Type in the game variable:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**game_variable**  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;***game***

2. Add the new_connection command:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;game_variable**.new_connection()**  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*game*___.new_connection()___

3. Add the name of the connection:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;game_variable.new_connection(**"Name of the Connection"**)  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*game.new_connection(*___"Front Door"___*)*

4. Add the location variable where the connection starts (the "from")  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;game_variable.new_connection("Name of the Connection"**, from_location_variable**)  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*game.new_connection("Front Door"*___, sidewalk___*)*

5. Add the location variable where the connection end (the "to")  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;game_variable.new_connection("Name of the Connection", from_location_variable**, to_location_variable**)  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*game.new_connection("Front Door", sidewalk*___, vestibule___*)*

6. Add the direction for going from the start location to the end location (like IN or NORTH):  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;game.new_connection("Name of the Connection", name_of_a_location_variable, name_of_a_location_variable**, DIRECTION**)  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*game.new_connection("Front Door", sidewalk, vestibule*___, IN___*)*

7. Add the reverse direction (the direction for going from the end location to the start location:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;game.new_connection("Name of the Connection", from_location_variable, to_location_variable, DIRECTION**, REVERSE_DIRECTION**)  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*game.new_connection("Front Door", sidewalk, vestibule, IN*___, OUT___*)*

8. Store the new connection in a variable:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**connection_variable =** game.new_connection("Name of the Connection", from_location_variable, to_location_variable, DIRECTION, REVERSE_DIRECTION)  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;***front_door =*** *game.new_connection("Front Door", sidewalk, vestibule, IN, OUT)*

One other thing. Those square brackets [] around the directions:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Square brackets are used for directions when you want to be able to type two different directions to go to the same place.  So, you  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;could type IN to go into a building.  Or EAST to go into the same building.  To make a connection have two directions go to a single  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;location:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;game.new_connection("Name of the Connection", from_location_variable, to_location_variable, **[DIRECTION1, DIRECTION2]**, **[REVERSE_DIRECTION1, REVERSE_DIRECTION2]**)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*game.new_connection("Front Door", sidewalk, vestibule,* ___[IN, EAST]___*,* ___[OUT, WEST]___*)*

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Note that where just IN used to be as the fourth piece of info needed by new_connection(), there is now [IN, EAST] as that fourth piece of  
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;information.
                                            

### To set where the game starts:
1. Type in the game variable:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**game_variable**  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;***game***

2. Use the new_player command:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;game**.new_player()**  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*game*___.new_player()___

3. Add a location variable:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;game.new_player(**location_variable**)  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*game.new_player(sidewalk)*

4. Store the new player in a variable:   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**player_variable =** game.new_player(location_variable)  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;***player =*** *game.new_player(sidewalk)*