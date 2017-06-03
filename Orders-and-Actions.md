Orders:
an order is mostly guid data, it is created by a viewmodel and sent via the messagepump, then stored in the manager for further processing. 

Actions:
an Action is created from an order during the manager subpulse, it is stored in an Entities OrderableDB. 

When a new Ship/Colony level feature is added, Order and Action classes will need to be written from the BaseOrder and BaseAction classes. 
a processor will also need to be written to interact with the new Action class. 

the general flow is this:
View displays a control to create a new order of the type.
Viewmodel creates a new concretion of the order type.
Viewmodel then sends the order to the message pump
the ECSLib timeloop dequeues the order from the messagepump then sends it to the manager where the ordered entity is.
the manager subpulse dequeues it from the manager and uses the order to create its respective action. 
the BaseOrder has an abstract CreateAction class which calls the constructor on the action. 
the new action is then enqueued into the Entites OrderableDB. 
the Action class's constructor must set the OrderableProcessor which gets called during the process updates, and should do any setup required for following process calls. it should also call orderProcessor.SetNextInterupt to set an interrupt at the time that it's due to complete.  

most actions will be fired on specific datetime interrupts, but the OrderableProcessor can also process all OrderableDB entitey actions for a given manager. 

