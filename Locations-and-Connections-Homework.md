# Locations and Connections Homework

1. Open IDLE  
2. Open wwif/homework/locations_list.txt
3. Open wwif/homework/locations.py  (You will code your homework in this file)  
4. **Save As locations.py as your_name.py**  (I would save as eping.py.)
5. Using the locations in locations_list.txt to write
   * 4 new location commands
   * 3 new connection commands, and
   * 1 command to create a player 
                                                                                                                                                                                                                                                                                                  
> REMEMBER: CTRL-C to copy, CTRL-V to paste.

## Handy Dandy Step-By-Step Reference:                                                                                                                                          
###  New Location command: **game.new_location()**                                                                                                                      
#### Requires 2 pieces of information:
1. The name of the location:  
   game.new_location(**"Name of Location"**)  

2. Then the description of the location (DON'T FORGET THE COMMA):  
   game.new_location("Name of Location"**,"Description of the location"**)  

#### Returns 1 Location object
1. Use a new variable name:                                                                                                                                                  
   **name_of_a_location_variable =** game.new_location("Name of Location","Description of the location")

                                                                                                                                                                
###  New Connection command: game.new_connection()                                                                                                                  
#### Requires 5(!) pieces of info:
1. The _name_ of the connection, like "Path", "Door", "Road".  
   game.new_connection(**"Name of the Connection"**)  

2. The _name_of_a_location_variable_ where the connection starts (the "from")  
   game.new_connection("Name of the Connection", **name_of_a_location_variable**) 

3. The _name_of_a_location_variable_ where the connection ends (the "to")  
   game.new_connection("Name of the Connection", name_of_a_location_variable, **name_of_a_location_variable**)  

4. The _direction_ for going from the start location to the end location (like IN or NORTH)  
   game.new_connection("Name of the Connection", name_of_a_location_variable, name_of_a_location_variable, **DIRECTION**)

5. The _reverse direction_ for going from the end location back to the start  (like OUT or SOUTH)
   game.new_connection("Name of the Connection", name_of_a_location_variable, name_of_a_location_variable, DIRECTION, **REVERSE_DIRECTION**)

#### But, what about those square brackets?  []
Square brackets are used for directions when you want to be able to type two different directions to go to the same place.  So, you could type IN to go into a building.  Or EAST to go into the same building.  To make a connection take two directions for one place:  
   game.new_connection("Name of the Connection", name_of_a_location_variable, name_of_a_location_variable, **[DIRECTION1, DIRECTION2]**, [REVERSE_DIRECTION])
                                            
###  New Player command: **game.new_player()**
#### Requires 1 piece of info
1. Location where the player should start:  
   game.new_player(**name_of_a_location_variable**)

#### Returns 1 Player object
1. Use a new variable name:  
   **name_of_player_variable =** game.new_player(name_of_a_location_variable)