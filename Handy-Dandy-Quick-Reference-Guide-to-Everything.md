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


## Actors and Animals
### Command to create an Actor or Animal:
######&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**actor_variable = Actor("name of actor")**  
######&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**animal_variable = Animal("name of animal")**  

*Examples:*

*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;angry_elf = Actor("angry elf")*  
*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;sad_polar_bear = Animal("sad polar bear")*

### Command to set your new character's starting location
######&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**actor_or_animal_variable.set_location(location_variable)**  

*Examples:*

*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;angry_elf.set_location(playground)*
*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;sad_polar_bear.set_location(upstairs)*

### Command to set limits on your new character's roaming (animal only)
######&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**animal_variable.set_allowed_locations([location_variable1, location_variable2, location_variable3])**  

*Example:*

*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;sad_polar_bear.set_allowed_locations([upstairs,vestibule,front])*

### Command to add a new character to the game
######&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**game_variable.add_actor(actor_or_animal_variable)**  

*Examples:*

*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;game.add_actor(angry_elf)*  
*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;game.add_actor(sad_polar_bear)*

### Command to add an in-game command for an actor or animal
######&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**actor_or_animal_variable.add_phrase("command", Say("What the game says after you use the game command"))**  

*Examples:*

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*angry_elf.add_phrase("chat", Say("The angry elf glares at you."))*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*sad_polar_bear.add_phrase("pet bear", Say("The polar bear smiles."))*  

### Command to add an in-game command with many responses:
######&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**actor_or_animal_variable.add_phrase("command", Say("What the game says after you use the game command"))**  

*Examples:*

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*angry_elf.add_phrase("chat", Say(["The angry elf glares at you.", "The angry elf snorts in derision.","The angry elf mutters to himself and turns his back on you."]))*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*sad_polar_bear.add_phrase("pet bear", Say(["The polar bear smiles sadly.","The polar bear licks your face sadly.","The polar bear closes its eyes sadly and dreams of playing in the snow."]))*  