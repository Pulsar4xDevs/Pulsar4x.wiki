#How it all works  
The game grabs the ComponentTemplate data from the json files when starting/loading a game, these define what is displayed to the player on the Component Design screen.
The player designs a component in the Component Design screen.  
The game takes what the player has defined in the Component Design screen and turns that into a Design Entity.  
the player can then research it, at which point it becomes available to build. (the player can also use it in a ship design before research is complete)  
The player designs a Ship in the Ship Design screen, the players designed components are all available here.  
The player builds a ship (or just the component)  
if a player builds a ship, the ship is built with the component installed on that ship as a component.  
if the player builds the component, the player can transport that component around as cargo.  
when the component is installed on a ship (or colony)  
The game re-calculates the ship's stats and updates any ship level datablobs as appropriate.  
the ship has a structure something like this:  
ShipEntity  
* ShipInfoDB  
* ComponentInstancesDB  
  * ComponentDesign  
    * ComponentInstance  
    * ComponentInstance  
  * ComponentDesign  
    * ComponentInstance  
* SomeOtherDB  

##1: Write the processors
I find it easiest to start off with the logic, while writing the logic you'll start to see what data the logic is going to need to have stored
this includes the Recalc Processor.

##2: Write the Ship/Colony level datablob
This will hold data that is specific to an instance of a ship or colony, but not specific to an instance of a component


##3: Write component level instance datablobs (if required)
if data for an instance of a component needs to be stored (for example, the cooldown on a specific weapon needs to be stored for that instance, but the amount of damage that the weapon does does not need to be stored in the *instance*, it can be kept in the *design* 

##4: Write component level design datablobs
These are postfixed with AtbDB they are the attributes that make up a component template and hold the data specific for a component design. 

##5: Write a ComponentTemplate
This is the Json data, it defines what the player can tweak when designing the component during the game.


