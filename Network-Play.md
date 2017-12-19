This is mostly hypothetical, some experiments have been done many months ago before getting back burnered.

This is how I see it working:
### Some Rules/Goals:
* Don't trust the client
* Don't send the client more information than what the player should legally have access to (harder than it sounds)
* Don't send information that the client can figure out by processing on it's own end. (we don't all have cheap unlimited T1 pipes)

### Previous Attempt:
There is experimental code in https://github.com/Pulsar4xDevs/Pulsar4x/tree/ECS-Comms
However this is very old code before the move to eto.forms. much of the generic network code had been done in that branch though, some of which could be re-used when the issue is re-visited.

The idea was a player would log onto the server using the faction ID and password,
the client would then request info that it did not have, i.e.
starsystem info required to calculate orbits for known starsystems
other known intel  etc.
the major problem with this is that ecs's datastructure is not really set up for this, an extremely simple example is the NameDB.
many entities have a NameDB, lets take a random planet. one faction names it "Dirt" another names it "Terra" another names it "EnemyHome".
The NameDB for the planet entity stores all these and will return a name for a given faction.
Sending the whole NameDB for this planet to the client breaks the second and third rules.  
It would allow a client to display the names of other factions to the player, it would offer some tidbits to teh player if s/he were able to get that info from the client data, the player would know that their homeworld had been stumbled across by a stealthy ship from another faction, without ever knowing the faction had entered the starsystem for example.  
While this may not seem like a *huge* intel win for the given player in this simple case, other cases could provide a massive boon.

To solve this problem, data would need to be sanitized before being sent to the client. figuring how to do this without writing a ton of boilerplate code could be a problem.


### Current thoughts on future implementation:
As of this writing we're attempting to implement a message pump. 
With this setup, the separation between the ecslib and the viewmodels make a good place to insert network code. 
the client (Viewmodel & Views) would connect to the ecslib, and pull updates via the messagepump. they would send messages too the messagepump to make changes to the faction. 
We'd probably look copying some of the ecslib processors over to the client so that it can update itself instead of requesting information each tick. (i.e. orbits)
The previously mentioned problem with data needing to be sanitized will be solved by ensuring datablobs are written so that they only contain data that a faction can legally know. (ie nameDB will no longer contain the names other factions have given the entites)
## Current Work:
In the MajorRefactor branch I began implementing the code from the old ECS-Comms branch back in.


Some features added:

### IGetValueHash interface
this interface is used instead of overriding GetHash(). 
it's currently implemented on ProtoEntity and some datablobs. 
possibly I'll only send datablobs with this interface across the network. 
basicaly the idea of this is: 
* Get a hash of the data the client has
* Request a hash from the server. 
* Compare the two. 
* If it doesn't match, compare hashes of objects down the tree. 
* Once we found the smallest item (ie, a datablob) where the hashes don't match, we request that data from the server.

This will allow a client to save local data, then update on connecting to a server later, without having to download everything. 
Problems:
Need to organize the datastructure a bit more hierarchical. 
Need to change how ownership works, currently there is not a particularly efficient way to get everything that a faction owns from a manager.
How the client should go about getting data:
* Connect to the server
* Connect/login to the faction. 
* Request hash of faction. 
* Request hash of known systems/managers
* Request Hash of Owned Entities in those managers. 
* Request Hash of datablobs in those entities. 
* Request Data it doesn't have. 

Other stuff that needs working out/streamlining:
Ownership need to be set when creating an entity. 
Changes to Owned entites need to be sent to the client. 
Though maybe not all - for example the client could create a new ship localy when one is finished being constructed, as long as the guid were given. 

Anything random *should* be sent by the server - IE the client shouldn't be able to game it by advancing in time ahead of the server to see how a dice roll comes out.
  
