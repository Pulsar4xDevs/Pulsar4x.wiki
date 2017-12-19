# How to get from one object to another.
this is an unfinished page on traversing the datastructure to get the data you need. 
## Going up:

To get the entity Owned by a specific Datablob: `Entity` `BaseDataBlob.OwningEntity`
To get an Entity's manager `EntityManager` `Entity.Manager()`
To get the subpulse: `EntityManager.ManagerSubpulse'

EntityManager 
Game Game

## Going Down:

`Game.GlobalManager.FindEntityByGuid()`
`Game.GlobalManager.FindEntityByGuid()`



EntityManager
List<Entity> GetAllEntitiesWithDataBlob<T>()
Entity GetFirstEntityWithDataBlob<T>()
bool FindEntityByGuid(Guid entityGuid, out Entity entity)

Entity
T GetDataBlob<T>()

