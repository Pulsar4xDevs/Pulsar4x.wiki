# ECS: Roadmap


This is a rough roadmap for the ECS re-write. It is really here to give us some short term goals and help define where/when we should release. In addition following this should help us get to a playable state and hopefully stay there. this should be a rough guide only.

Some Phases/Tasks can/will be done in parrellel.

## Prelim: Architecture Rework
Currently, the communication between UI and ECSLib is problimatic and has been for some time. see github issues for more info.
Current thought is a message pump should solve these problems.
we need to prototype a messagepump and implement enough to test how well it will work and how much of an extra load it will create when adding new datablob features.

## Update: Messagepump didn't work out as planned, instead I ended up moving the viewmodels and netcode into the ecsproject, this seems to have fixed the majority of the problems I was having with it. 

Other goals for this and continuing architectural rework/refactors is to get to a place where adding new component features does not require editing existing files, but only creating new files (new datablobs, processors, viewmodels, views, and static data componentTemplates.)

### Phase 1: Initial Message Pump interface  - N/A
#### Task 1: IncomingMessage Interface       - N/A
#### Task 2: OutgoingMessages hooks          - N/A
Implement for future goal of multiple clients.
### Phase 2: Proof of concept Orders         - Done
#### Task 1: orders for at least two datablob features - 1/2 done.   
Movement and cargo are good ones, since they are interlocked and depend on each other. 
Maybe a construction order as well, since that has a lot of intricacies (adding, removing, reordering etc)   
#### Task 2: Write tests for orders.
### Phase 3: UI elements
#### Task 1: update UI using OutgoingMessages.
the system map & a control that uses nested lists/dictionaries of objects.
#### Task 2: Send Orders and using IncomingMessages.
### Phase 4: Decide wheather we're happy with the result.
How much work will it be to implement/convert new datablob fetures?  
Is it expandable for future internet clients?
Is it responsive enough?
### Phase 5: Refactor                         - Mostly Done
#### Task 1: renaming 
#### Task 2: removing dead code
#### Task 3: writing more tests (move tests into respective projects rather than a separate test project?)

## Goal 1: Single System MiniGame
Because ordering ships around and shooting at *something* is more fun.
### Phase 1: Clean up UI
#### Task 1: a generic Entity control
with tabs? for each datablob feature.            - Not sure this works as well as I'd though astheticaly.
#### Task 2: Generic datablob feature controls
task 1 entity control should dynamically add the correct controls depending on what datablobs the entity has.
once enough has been added, remove the colony view control.
### Phase 2: Movement                            - Enough done for now. 
hopefully most of this will have been completed in the previous goal/phases.

### Phase 3: End of life event
#### Task 1: Asteroid heading for earth
currently completed.
#### Task 2: Ship order UI etc to move a ship to asteroid
#### Task 3: Auto naming of Entitys
### Phase 4: Damage and Weapons
#### Task 1: Damage/destruction to earth colony on asteroid collision.
#### Task 2: basic ship Weapon
damage, orders and ui elements.
#### Task 3: Gameplay:
player must order the ship to move and shoot down the incoming asteroid to survive.  

#### Phase 5: Refactor.

## Goal 2: Industry and Economy

### Phase 2: Construction
#### Task 1: Industry Components capable of building ships.
#### Task 2: UI and Orders for Task 1.
#### Task 3: Gameplay:
Increase number of ELE asteroids, create some default designs to build, player will need to build the right number of the right types of ships to survive.

### Phase 1: Component and Ship design
#### Task 1: Component Construction
mostly ui cleanup/improvements. the ECSLib side *should* be solid enough to use as is currently written.
#### Task 2: Ship Design:
some ECSLib side may have to be improved for this. but mostly UI side.
#### Task 3: Gameplay:
Player must now design the right types of ships to survive.
### Phase 3: Exploitation and Cargo transfer.  
#### Task 1: System Body Scanning.

### Phase 4: Fog of war and Sensors.
player will now have to set up a sensor net and find incoming asteroids to survive.
#### This is somewhat done though I'm not sure I'm completely happy with it. 
each faction has an entity of everything that the sensors pick up, the map/UI displays only entities that the faction owns. could end up being resource (memory) intensive as we've got multiple copies of entities i.e. the actual entity, then a copy for each faction that knows about it. so far we only have passive RF sensors. No differentiation between IR, Visual etc, the player can select what frequency the detector is most efficient at 'seeing'.
more work needs to be done esp wrt planet and grav point surveys. (should different frequencies pick up different minerals? one freqency picks them all up? what?)

## Goal 3: Factions, Research and Other System exploitation.

# Future Features (old goal list)

Goal: Expand on construction cycle, add research.

* Add population to colonies (will require a minimum possible implementation of species I think) (done? work could be done on a species creation ui)
* Add population growth
* Add Currency
* Add Wealth generation to colonies based on population size.
* Make existing installations use wealth.
* Add research labs
* Add research projects: suggested, mining rate, refining rate, research rate. This may need a placeholder for commanders.

### Release 3###

Goal: Add civilian commanders

* Add Governors to colonies.
* Add Scientists to Research.
* Add Sectors to factions, allow Sector Governors.
* Add sector Command Installation
* Add Commander Training Facility/Installation.
* Add sector/Governance related research.

###Release 4###

Goal: Civilian shipping - Basic.

* Add Shipyards (civ only)
* Add ship classes, stored in Faction
* Add placeholder engine Component (placeholder for now, actual advanced engine stuff can wait for Military later)
* Add Fuel Tank Component
* Add placeholder Engineering Space Component (again full implementation can wait as civs don't do maintenance)
* Add the ability to build Ships
* Add Crew space Component
* Add research for all of these ship components.
* Add shipyard rate/cost research.

###Release 5###
Goal: Civilian shipping Cont.

* Add Cargo Hold Component
* Add the ability to Move installations
* Add Cryo Hold Component and Research
* Add the ability to move Population
* Add a view and viewmodel to move cargo between entites, should be just two CargoViews with some extra buttons. CargoView and viewmmodel will need updating to enable selection of a row.
* Add ship commanders in a basic fashion.
* Add Geo Scanners component and Research
* Starting this release minerals on bodies should be hidden until scanned.

###Release 6###

Goal: Develop the galaxy.

* Decide if the game will be like Aurora and generate each system when first explored or if we will pre generate all systems (which is what is happen right now).
* Start generating Jump points, things to consider:
    * Decide how to generate links, pure randomly or in a pattern, e.g. spiral, sphere, tree, circular web, etc.
    * Decide how many jump points should be in each system.
* Add Grav point survey component(as civ component). Also add the research.
* Add Jump Engine Component and research.

###Release 7###

Goal: More Construction and Mining

* Spend some time adding content, e.g.:
    * A full list of minable minerals/gases. e.g. be nice if there were some gases that only occurred on gas giants needed for specific tech.
    * More refined products.
* Add some other installations like Auto mines, Mass drivers, Space ports, Finacial Centres, etc. (note we might want to think about what we really want to do here to help differentiate from Aurora).
* Add some of the missing Civ economy Techs, like Wealth Generation.

###Release 8###

Goal: Terraforming etc.

* Make species take into account planet atmo and gravity.
* Add Terraforming Installation
* Add terraforming> It would be worth considering how this would work, i.e. does it take into account surface water, presence of basic/advanced life, etc. It can be more than gases.\
* Add infrastructure installation
* Add terraforming Research.

###Release 9###

Goal: Industrial Shipping

* Add the follow Ship Components:
     * Construction Modules
     * Refinery Modules
     * Terraforming Module.
     * Mining Modules (one for solids one for gases maybe?)
     * Tractors
     * Space habs
     * Cargo handling
* Add Research for the above modules.

###Release 10###

Goal: Space Stations. This needs some more design work before implementation.

* Add jump gate component (special as it can only be built on s station).
* Allow the creation of a space station on a specific orbit.
* Allow the construction of a station on a jump gate (would get a free gate component?). this would not have an orbit.
* Add in any related Research.

###Release 11###

Goal: Friends. I expect this to be a hard release as it would include a lot of changes.

* Minimal, economy only, Non-Player Factions (NPFs).
* Basic diplomacy. no war just yet, only natural and then several forms of trade agreement.
* Some way for the player factions and NPF to define territory, could be very simple at this stage, e.g. wherever the faction has a colony with something on it.

###Release 12###

Goal: Complicated Friends.

* Allow multiple Faction on a single body.
* More complicated Diplomacy, e.g. specifying No fly Zones/Neutral Zones/Civ only Space etc. and anything else that help smooth relation with someone you share a planet with ;)
* more complicate territory, e.g. the ability to lay claim to a system even if you don't have a presence in it.

###Power Goals###

The following are power goals for the Civ economy. None of this is needed for a 1.0 release.

* Add in Civilian Corporations. these could be limited to the player to specific roles, e.g. shipping lines and CMC in Aurora, or run the entire economy. You could have Civ controlled shipyards, construction factories and refineries, and more. the player should be able to auction Colonization rights off to worlds (thus controlling Civ Corps spread) and they should be able to purchase any service the Civ economy has capabilities for. The end goal would be a player who build no industry of their own but instead guides the Civ Corps to build what he needs. The Corps should pay taxes. the Corps should interact with one another, e.g. a Shipbuilder who owns a shipyard should build ships for a shipping line. maybe even allow the player to play as one of these Corporations?

* Make use of AI to control (player owned) Civ shipping, i.e. Aurora Conditional orders but better. Best method would be to allow player created AI scripts.

* Add in population unrest and possibly even succession of unhappy colonies.

* Add in voluntary de-colonization, where colonies are made to be separate faction (NPF) in their own right.

* Add some basic AI to Governors, so that they can make decision for you. E.g. a Governor on a new colony should be able to follow a "Increase Mining Output" command and know that he should build mines, grow the population to support more mines and maybe purchase mines from the Civ Corps.

* Better Taxation/Finance. Should be able to control taxation, see precise details of a colonies profit/loss and give a local governor discretion to spend some profit to grow the colony.

##Phase 1: Military##

Anything related to Combat. I suggest this be sub divided into Space based combat and Ground based combat. I would leave ground based combat to last. This phase should only be started once the economy is mostly done. Release details to be decided.

The following covers only space based combat. Instead of Auroras simple style of ground combat I expect we will want something more. Someone should really write up a design doc for it before we lay down a roadmap.

###Release 1###

Goal: Get some ground work done, specifically Commanders.
Prerequisites: Economy Release 5 should be completed before starting on this. The basic commander stuff is needed.

* Add Ranks and Promotions. Ranks should be customizable by the player (static Data). Promotions should be based on a variety of factors.
* Add most (if not all) of the various Commander bonuses etc.
* Add the ability for the player to award medals.
* Add tracking of an officers career.
* Add Flag Bridge component.

###Release 2###

Goal: More ground Work. Naval Organization.

* Allow ships to be formed into task groups/units that can be commanded as a single entity.
* Setup creation of Command branches with flag offices as commanders and junior offices as staff.
* Allow ships/TaskGroups to be put under the command of a flag officer.
* Allow flag offices to be placed under the command of more senior flag offices. Then  end result should be a tree like structure for Naval Organization.
* Make Commander bonuses propagate down the Naval Organization tree.
