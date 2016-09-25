#How to get from one object to another.
this is an unfinished page on traversing the datastructure to get the data you need. 
##Going up:

BaseDataBlob
Entity OwningEntity

Entity
EntityManager Manager

EntityManager 
Game Game

##Going Down:

Game



EntityManager
List<Entity> GetAllEntitiesWithDataBlob<T>()
Entity GetFirstEntityWithDataBlob<T>()
bool FindEntityByGuid(Guid entityGuid, out Entity entity)

Entity
T GetDataBlob<T>()

