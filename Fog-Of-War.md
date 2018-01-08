A player should only be able to see what the player should know about, I guess this goes without saying, however clients should only get sent the data that the player should know about, and the ui views should only have access to data that the player should know about. 

technically, viewmodels should only get and only make public the legal data, this is a little less important than clients, since if the player really wanted to, they could get access to the data anyway.
however, more importantly, viewmodels should attempt to work only with the legal data since the same viewmodels will be used as a client, so they need to be able to handle not having illegal data. 

Currently, when an entity gets detected by sensors, the faction gets a partial clone of the entity that got detected. 
clients get sent a copy of everything that is owned by the faction. 
if viewmodels stick to dealing with this data, then the same viewmodels (and views) will work on the client as well as the host without any changes. 

see also the Sensors and Detection wiki pages for details on entites are detected. 
 