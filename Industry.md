![](https://github.com/Pulsar4xDevs/Pulsar4x/blob/ECS-CrossPlatform/doc/Industryflowchart.jpg)


##Datablobs:
`CargoStorageAtbDB` This defines a components storage amount and type. 

`CargoStorageDB` This defined an ship or colony entities total storage. (gets calculated when a component with the CargoStorageAtbDB gets added to the entity)





##Others:
CargoTypeSD  defines cargo types. other carogable stuff such as minerals, materials etc have a CargoTypeID. 
Cargo components can add storage of a single type via the CargoStorageAtbDB.

Component and Installations are a tad tricky as far as cargo goes, currently they are stored in the CargoDB as a dictionary<Guid,List<Entity>> the Guid key being the cargoTypeID, and the List<Entity> is a list of component *Instance* Entites.  
I may change this in the future to be Dictionary<Guid, Dictionary<Entity,<List<Entity>>>> first dictionary key being the cargoTypeID second dictionary key being the DesignEntity, the list being the Instances. 
this should make it similar to the ComponentInstancesDB.

Where should components/installations go when they get constructed?
I'm inclined to think they should go straight into cargo, then have another process to install them.
the reason for this is that what happens when a ship type entity which has the ability to construct installations?
if installations immediately get installed, a ship would get a new component that might be meant for  the colony. 
this needs thinking about.
