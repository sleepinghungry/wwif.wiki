# Handy Dandy Guide to Items
## Quick Reference
### Command to create a new item:  
######&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**object_variable = location_variable.new_object("Object Name","Object description")**

*Example:*

*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;key = sidewalk.new_obejct("key","a small silver key")*
  
### Command to make an object required somewhere:
######&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**location_variable.make_required(object_variable)**  
######&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**connection_variable.make_required(object_variable)**  

*Examples:*

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*office.make_required(key)*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*office_door.make_required(key)*
    
### Command to make a new in-game command:
######&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**variable.add_phrase("command", Say("What the game says after you use the game command"))**  

*Example:*

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*key.add_phrase("rub key", Say("This is not a magic lamp."))*
    
## Step-By-Step Guide
### To create a new item
1. Choose your location variable for where you want the item to first appear:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**location_variable**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Example: sidewalk*

2. Attach the new_object command to it:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;location_variable **. new_object()**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Example: sidewalk.new_object()*

3. Pick a name for your new object:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;location_variable.new_object(**"object name"**)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Example: sidewalk.new_object("stick")*

4. Pick a description for your new object:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;location_variable.new_object("object name", **"Object Description"**)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Example: sidewalk.new_object("stick","a wooden stick")*

5. Store your new object in a variable:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**object_variable =** location_variable.new_object("object name", "object description")  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Example: stick = sidewalk.new_object("stick","a wooden stick")*

### To add an in-game command for an object
1. Choose what object you want to make an in-game command for:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**object_variable**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Example: stick*

2. Attach the add_phrase command to it:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;object_variable **. add_phrase()**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Example: stick.add_phrase()*

3. Add the in-game command:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;object_variable.add_phrase(**"in-game command"**)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Example: stick.add_phrase("wave stick")*

4. Add what the game says when the in-game command is used:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;object_variable.add_phrase("in-game command" **,Say("What the game will say.")**)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Example: stick.add_phrase("wave stick",Say("You feel like a powerful wizard!"))*

### To make an item a requirement for a location or connection
1. Choose what you want a requirement for:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**location_or_connection_variable**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Example: office_door*

2. Add the make_requirement command:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;location_or_connection_variable **. make_requirement()**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Example: office_door.make_requirement()*

3. Add the item that is required for your location or connection  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;location_or_connection_variable. make_requirement(**item_variable**)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Example: office_door.make_requirement(key)* 