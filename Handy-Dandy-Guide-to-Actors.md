# Handy Dandy Guide to Actors
## Step-By-Step Guide
### To create a new actor
1. Use the Actor command:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Actor()**  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;***Actor()***

2. Insert the name of your new character:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Actor(**"name of character"**)  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Actor(*___"angry elf"___*)*

3. Store your new character in a variable:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**actor_variable =** Actor("name of character")  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;___angry_elf =___ *Actor("angry elf")*

### To set your new characters starting location
1. Type in the actor variable:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**actor_variable**  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;***angry_elf***

2. Attach the set_location command to it:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;actor_variable**.set_location()**  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*angry_elf*___.set_location()___

3. Add the location_variable of the starting location:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;actor_variable.set_location(**location_variable**)  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*angry_elf.set_location(*___playground___*)*


### To add an in-game command for an actor
1. Choose what actor variable you want to attach a special command to:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**actor_variable**  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;***angry_elf***

2. Attach the add_phrase command to it:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;actor_variable**.add_phrase()**  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*angry_elf*___.add_phrase()___

3. Add the in-game command as the first piece of info needed by the add_phrase command:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;actor_variable.add_phrase(**"in-game command"**)  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*angry_elf.add_phrase(*___"chat"___*)*

4. Add what the game says when the in-game command is used (THERE ARE TWO END PARENTHESES!!!):  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;actor_variable.add_phrase("in-game command"**, Say("What the game will say.")**)  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*angry_elf.add_phrase("chat"*___, Say("The angry elf glares at you as you attempt to start a conversation.")___*)*

### To add the character to the game
1. Use the game variable:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**game_variable**  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;***game***
   
2. Add the add_actor command to it:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;game_variable**.add_actor()**  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_game_***.add_actor()***

3. Add the actor variable as the actor to be added to the game:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;game_variable.add_actor(**actor_variable**)  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*game.add_actor(*___angry_elf___*)*

### To create a new animal (or any character that moves around the game on their own) to the game

### TBD: point to the previous sections for the same commands.  Add the set_allowed_locations command.  Add the Say multiple commands.  Add the phrase-custom action command.