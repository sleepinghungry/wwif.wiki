# Handy Dandy Quick Reference Guide to Everything
## Locations and Connections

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
    
