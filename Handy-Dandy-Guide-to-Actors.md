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


### To add an in-game command for an actor (this will work for animals too)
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
1. Use the Animal command:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Animal()**  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;***Animal()***

2. Insert the name of your new character:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Animal(**"name of character"**)  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Animal(*___"angry elf"___*)*

3. Store your new character in a variable:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**animal_variable =** Animal("name of character")  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;___sad_polar_bear =___ *Animal("sad polar bear")*

### To set your animal's starting location
1. Type in the animal's variable:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**animal_variable**  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;***sad_polar_bear***

2. Attach the set_location command to it:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;animal_variable**.set_location()**  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*sad_polar_bear*___.set_location()___

3. Add the location_variable of the starting location:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;animal_variable.set_location(**location_variable**)  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*sad_polar_bear.set_location(*___upstairs___*)*

### To set where your animal is allowed to roam
1. Type in the animal's variable:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**animal_variable**  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;***sad_polar_bear***

2. Attach the set_allowed_locations command to it:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;animal_variable**.set_allowed_locations()**  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*sad_polar_bear*___.set_allowed_locations()___

3. Add a list of location variables to the set_allowed_locations command.  A list is made by using square brackets [].  Each item in the list is separated by commas [list_item1, list_item2, list_item3]:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;animal_variable.set_allowed_locations(**[location_variable1, location_variable2, location_variable3]**)  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*sad_polar_bear.set_allowed_locations(*___[upstairs, vestibule,front]___*)*

### To add the animal to the game
1. Use the game variable:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**game_variable**  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;***game***
   
2. Add the add_actor command to it:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;game_variable**.add_actor()**  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_game_***.add_actor()***

3. Add the actor variable as the actor to be added to the game:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;game_variable.add_actor(**animal_variable**)  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*game.add_actor(*___sad_polar_bear___*)*

### To add a list of responses to a single in-game command (works for items, actors, and animals)
1. Choose what animal variable you want to attach a special command to:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**animal_variable**  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;***sad_polar_bear***

2. Attach the add_phrase command to it:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;animal_variable**.add_phrase()**  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*sad_polar_bear*___.add_phrase()___

3. Add the in-game command as the first piece of info needed by the add_phrase command:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;animal_variable.add_phrase(**"in-game command"**)  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*sad_polar_bear.add_phrase(*___"chat"___*)*

4. Add the Say command (Yes, we're putting a command INSIDE another command!):  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;animal_variable.add_phrase("in-game command"**, Say()**)  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*sad_polar_bear.add_phrase("chat"*___, Say()___*)*

5. Add a list of things the game will say when the in-game command is used.  Remember, a list is made by using square brackets [].  Each item in the list is separated by commas [list_item1, list_item2, list_item3]:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;animal_variable.add_phrase("in-game command", Say(**["A lot of text.","Some more text.","One other piece of text."]**))  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*sad_polar_bear.add_phrase("pet sad polar bear"*, Say(___["The polar bear seems happier","The polar bear licks your face.","The polar bear closes its eyes, dreaming of playing in the snow."]___)*)*
