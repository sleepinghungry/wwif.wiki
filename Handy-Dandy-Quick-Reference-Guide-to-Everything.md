# Handy Dandy Quick Reference Guide to Everything (So Far)
## Locations and Connections
### Command to create a new location:
######&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**location_variable = game_variable.new_location("Name of Location","Description of Location")**

*Example:*

*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;sidewalk = game.new_location("Sidewalk","You are on a paved sidewalk.")*

### Command to create a new connection:
######&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**connection_variable = game_variable.new_connection("Name of Connection", from_location_variable, to_location_variable, DIRECTION, REVERSE_DIRECTION)**
######&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**connection_variable = game_variable.new_connection("Name of Connection", from_location_variable, to_location_variable, [DIRECTION1, DIRECTION2], [REVERSE_DIRECTION1, REVERSE_DIRECTION2])**

*Examples:*

*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;front_door = game.new_connection("Front Door", sidewalk, vestibule, IN, OUT)*  
*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;front_door = game.new_connection("Front Door", sidewalk, vestibule, [IN, EAST], [OUT, WEST])*

### Command to set the location where the game starts:
######&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**player_variable = game_variable.new_player(location_variable)**

*Example:*

*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;player = game.new_player(sidewalk)*

## Items
### Command to create a new item:  
######&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**item_variable = location_variable.new_object("item name","item description")**

*Example:*

*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;key = sidewalk.new_obejct("key","a small silver key")*
  
### Command to make an item required somewhere:
######&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**location_variable.make_requirement(item_variable)**  
######&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**connection_variable.make_requirement(item_variable)**  

*Examples:*

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*office.make_requirement(key)*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*office_door.make_requirement(key)*
    
### Command to make a new in-game command:
######&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**item_variable.add_phrase("command", Say("What the game says after you use the game command"))**  

*Example:*

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*key.add_phrase("rub key", Say("This is not a magic lamp."))*
    