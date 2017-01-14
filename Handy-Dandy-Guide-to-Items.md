# Handy Dandy Guide to Items
## Step-By-Step Guide
### To create a new item
1. Choose your location variable for where you want the item to first appear:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**location_variable**  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;***sidewalk***

2. Attach the new_object command to it:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;location_variable**.new_object()**  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*sidewalk*___.new_object()___

3. Pick a name for your new item:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;location_variable.new_object(**"item name"**)  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*sidewalk.new_object(*___"stick"___*)*

4. Pick a description for your new item:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;location_variable.new_object("item name", **"item description"**)  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*sidewalk.new_object("stick"*___,"a wooden stick"___*)*

5. Store your new item in a variable:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**item_variable =** location_variable.new_object("item name", "item description")  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;___stick =___ *sidewalk.new_object("stick","a wooden stick")*

### To add an in-game command for an item
1. Choose what item you want to make an in-game command for:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**item_variable**  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;***stick***

2. Attach the add_phrase command to it:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;item_variable**.add_phrase()**  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*stick*___.add_phrase()___

3. Add the in-game command:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;item_variable.add_phrase(**"in-game command"**)  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*stick.add_phrase(*___"wave stick"___*)*

4. Add what the game says when the in-game command is used (don't forget the two end parenthesis at the end):  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;item_variable.add_phrase("in-game command"**, Say("What the game will say.")**)  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*stick.add_phrase("wave stick"*___, Say("You feel like a powerful wizard!")___*)*

### To make an item a requirement for a location or connection
1. Choose what you want a requirement for:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**location_or_connection_variable**  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;***office_door***

2. Add the make_requirement command:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;location_or_connection_variable **. make_requirement()**  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*office_door*___.make_requirement()___

3. Add the item that is required for your location or connection  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;location_or_connection_variable. make_requirement(**item_variable**)  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*office_door.make_requirement(*___key___*)* 