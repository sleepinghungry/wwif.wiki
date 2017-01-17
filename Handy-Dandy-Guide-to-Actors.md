## Step-By-Step Guide
### To create a new actor or animal:  
_(Animals can roam around to different locations, actors have to stay in a single location)_  

1. Use the Actor or Animal command:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Actor_or_Animal()**  
*Example for Actors:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;***Actor()***  
*Example for Animals:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;***Animal()***

2. Insert the name of your new character:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Actor_or_Animal(**"name of character"**)  
*Example for Actors:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Actor(*___"angry elf"___*)*  
*Example for Animals:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Animal(*___"sad polar bear"___*)*  

3. Store your new character in a variable:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**actor_or_animal_variable =** Actor_or_Animal("name of character")  
*Example for Actors:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;___angry_elf =___ *Actor("angry elf")*  
*Example for Animals:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;___sad_polar_bear =___ *Animal("sad polar bear")*

### To set your new character's starting location
1. Type in the actor or animal variable:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**actor__or_animal_variable**  
*Example for Actors:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;***angry_elf***  
*Example for Animals:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;***sad_polar_bear***

2. Attach the set_location command to it:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;actor_or_animal_variable**.set_location()**  
*Example for Actors:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*angry_elf*___.set_location()___  
*Example for Animals:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*sad_polar_bear*___.set_location()___  

3. Add the location_variable of the starting location:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;actor_or_animal_variable.set_location(**location_variable**)  
*Example for Actors:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*angry_elf.set_location(*___playground___*)*  
*Example for Animals:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*sad_polar_bear.set_location(*___upstairs___*)*  

### To add an in-game command for an actor or animal
1. Choose what actor variable you want to attach a special command to:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**actor_or_animal_variable**  
*Example for Actors:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;***angry_elf***  
*Example for Animals:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;***sad_polar_bear***  

2. Attach the add_phrase command to it:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;actor_or_animal_variable**.add_phrase()**  
*Example for Actors:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*angry_elf*___.add_phrase()___  
*Example for Animals:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*sad_polar_bear*___.add_phrase()___

3. Add the in-game command as the first piece of info needed by the add_phrase command:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;actor_or_animal_variable.add_phrase(**"in-game command"**)  
*Example for Actors:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*angry_elf.add_phrase(*___"chat"___*)*  
*Example for Animals:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*sad_polar_bear.add_phrase(*___"chat"___*)*  

4. Add the Say command (Yes, we're putting a command INSIDE another command!):
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;actor__or_animal_variable.add_phrase("in-game command"**, Say()**)  
*Example for Actors:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*angry_elf.add_phrase("chat"*___, Say()___*)*  
*Example for Animals:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*sad_polar_bear.add_phrase("chat"*___, Say()___*)*

5. Add what the game says when the in-game command is used:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;actor_or_animal_variable.add_phrase("in-game command"**, Say("What the game will say.")**)  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*angry_elf.add_phrase("chat"*___, Say("The angry elf glares at you as you attempt to start a conversation.")___*)*  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*sad_polar_bear.add_phrase("chat"*___, Say("The polar bear groans sadly.")___*)*  

### To add the character to the game
1. Use the game variable:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**game_variable**  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;***game***
   
2. Add the add_actor command to it:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;game_variable**.add_actor()**  
*Example:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_game_***.add_actor()***

3. Add the actor or animal variable:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;game_variable.add_actor(**actor_or_location_variable**)  
*Example for Actors:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*game.add_actor(*___angry_elf___*)*  
*Example for Animals:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*game.add_actor(*___sad_polar_bear___*)*

### To set where your animal is allowed to roam (animal only command):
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

### To add a list of responses to a single in-game command (works for items, actors, and animals)
1. Choose what item, actor, or animal variable you want to attach a special command to:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**item_actor_or_animal_variable**  
*Examples:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;***red_ball***  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;***angry_elf***  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;***sad_polar_bear***

2. Attach the add_phrase command to it:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;item_actor_or_animal_variable**.add_phrase()**  
*Examples:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*red_ball*___.add_phrase()___  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*angry_elf*___.add_phrase()___  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*sad_polar_bear*___.add_phrase()___  

3. Add the in-game command as the first piece of info needed by the add_phrase command:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;item_actor_or_animal_variable.add_phrase(**"in-game command"**)  
*Examples:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*red_ball.add_phrase(*___"bounce ball"___*)*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*angry_elf.add_phrase(*___"chat"___*)*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*sad_polar_bear.add_phrase(*___"pet polar bear"___*)*  

4. Add the Say command (Yes, we're putting a command INSIDE another command!):  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;item_actor_or_animal_variable.add_phrase("in-game command"**, Say()**)  
*Examples:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*red_ball.add_phrase("bounce ball"*___, Say()___*)*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*angry_elf.add_phrase("chat"*___, Say()___*)*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*sad_polar_bear.add_phrase("pet polar bear"*___, Say()___*)*  

5. Add a list of things the game will say when the in-game command is used.  This list will go in the Say command.  Remember, a list is made by using square brackets [].  Each item in the list is separated by commas [list_item1, list_item2, list_item3]:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;item_actor_or_animal_variable.add_phrase("in-game command", Say(**["A lot of text.","Some more text.","One other piece of text."]**))  
*Examples:*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*red_ball.add_phrase("bounce ball"*, Say(___["This is fun!","The ball bounces happily."]___)*)*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*angry_elf.add_phrase("chat"*, Say(___["The elf glares back at you.","The elf mutters to himself.","The elf turns his back on you."]___)*)*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*sad_polar_bear.add_phrase("pet sad polar bear"*, Say(___["The polar bear seems happier","The polar bear licks your face.","The polar bear closes its eyes, dreaming of playing in the snow."]___)*)*  