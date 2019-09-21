# InitMod
InitMod is short for initialize mod, in the starter project it is used to add the schematics of the mod into the game's list of schematics. InitMod can be used for much more than this such as spawning actors into the world, we will go further into this in later tutorials. 

# Init events
### PreInit
- Will run before the level is loaded. 

### Init 
- Will run while the level is being loaded. 

### PostInit
- Will run after the level has loaded. Most modifications you make will take place when PostInit is called.

# How our InitMod works
Creating an array of schematics allows us to easily add multiple schematics at once. Below is an image of how you can add your schematic(s) to this array.

![](https://i.imgur.com/7YlMS7c.png)

Once the blueprint has the schematic(s) it needs it executes a function for each one using a forEach loop. For each schematic in the array it will test if that schematic is already in the available schematics list, then tests is that schematic is in the purchased schematics list. If both of these tests are false it adds the schematics to the available schematics list and thus adds it to the game.  

![](https://i.imgur.com/515swiB.png)