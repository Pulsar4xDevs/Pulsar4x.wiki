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
the ECSLib timeloop deques the order from the messagepump then 