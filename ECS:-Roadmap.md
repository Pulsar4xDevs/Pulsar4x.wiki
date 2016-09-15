#ECS: Roadmap#
##This whole page is kinda out of date.  
goals have changed somewhat and the focus has turned to getting ships moving and shooting first, since that's a bit more fun as a playable release, this page needs updating, for now chat in irc is best. 

This is a rough roadmap for the ECS re-write. It is really here to give us some short term goals and help define where/when we should release. In addition following this should help us get to a playable state and hopefully stay there. this should be a rough guide only.

Also this roadmap doesn't take into account the UI. as a general rule a minimal UI should be present for each feature. Developers are discouraged from developing UI that doesn't work due to missing features in the engine.

Ideally each release shouldn't take more then a month or so to complete.

##Phase 1: Industry & Economy##

As the economy is generally simpler then most of the Combat stuff work on the economy should start there.

###Release 1###

Goal: Most basic possible construction cycle.

* System Generation (done)
* Factions (minimum possible) (done)
* Colonies (minimum Possible) 
* Installations:
    * Construction factories (needs Industry UI work)
    * Mines (done)
    * Refineries (maybe just with a simple reaction for now, to prototype, expand on it later as needed) (needs Industry UI work)
* Constructions Cycle. it should be possible to build new factories, mines and Refineries using refined minerials. you should also be able to Mine minerals and Refine minerals. i.e. the process should be self sustaining. (needs Industry UI work)
* GameTick and UI refresh update. 

###Release 2###

Goal: Expand on construction cycle, add research.
* Save/Load fixes and full test suite for save/load. 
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