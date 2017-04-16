This page is a quick list of ideas and a plan to fix some of the current issues which have been plaguing the current implementation. 

stuff where I've talked about having implemented something is done in the ECS Experimental branch. 

Issues:  
1. Communication between the ECSLib and the ViewModels is messy and due to the nature of the game has some efficiency problems. 
2. Fog of war needs to get sorted before we paint ourselves into a corner. 
3. 1 & 2 need to be solved in such a way that future multiplayer implementation doesn't become impossible/hard. 
4. Orders are currently not implemented in quite the right place. 

These issues are somewhat interrelated and need to be solved in such a way that they work together. 

Proposed Solution:
A message pump to:  
Queue orders from the player to the ECSLib.  
Queue update notifications from the ECSLib to the viewmodels/UI

Datablobs to hold UI specific data for specific components. 
Datablobs to hold rendering specific data for the systemMap
the above should help solve #3.

Datablobs to hold Faction knowledge for each system, 
I've implemented a FactionSystemKenDB which gets held in an entity created in the StarSystemFactory. 
it should contain a list of all Entites known to that faction for that star system, we will likely need to create entities for sensor contacts rather than using the actual entity that the sensor picks up. this sensor contact entity will contain rendering/UI datablobs.  
The UI Viewmodel can then request a list of Entites from the FactionSystemKenDB and get the datablobs from those entites without the risk of giving the UI data it shouldn't have (ie data regarding another faction that it does not yet know about) this will also help #3 

I've implemented an OrderQueue in the EntityManager, and the ManagerSubLoop dequeues the messages in this queue before processing the subloop. 
I've implemented a MessagePump class which holds an MessagesInQueue and an MessageOutQueue, Game has an instance of this class, and TimeLoop iterates through the MessagesInQueue and routes the orders to the EntityManager's OrderQueue. 
current issues with the implemntation as I've done it are: 
If messages get constantly added to the InQueue faster than the ECSLib can process them, it'll get stuck and never fire the subpulses, whether this is actually an issue or not remains to be seen. if we could get it to route messages while it's waiting for the EntityManagers to run their subpulses, and while it's waiting for the stopwatch it would probably be preferable. 

Currently the viewmodels read data directly off datablobs, I'm tempted to end that completely and only let it read data handed to it via the messagepump - which could make the outgoing message queue somewhat memory heavy, but we'd have to do something along similar lines for a network client anyway. this would also likely increase memory usage, as we'd have the same data stored in the ECSLib and also in the Viewmodel. We'd also have to be careful to only send/store data in the outqueue that the UI is interested in knowing about. 


Orders:

Order objects inherit from a base order class. many processors will need to have a public class which inherits from the base class for their specific order.
the base order class has an OrderableProcessor field 

Order Processors will need to implement the OrderableProcessor Interface. this allows any Processor that implements the interface to receive an order via the ProcessOrder(Game, Order) method.  

An order object is created in the UI (an object which inherits from the base order class).
Gets passed to the messagepump and enqueued in the MessagesInQueue.
Timeloop dequeues and Routes orders from the messagepump.MessagesInQueue to thier respective entityManger.OrdersQueue
ManagerSubPulse Dequeues messages from the entityManager.OrderQueue and enqueues them into their respective Entity orderableDB.OrderQueue. 
(sounds roundabout but doing it this way should reduce threading problems and odd race conditions) 

OrdersProcessor processes all entities that have the OrderableDB in the manager by calling:
Order nextOrder = orderDB.queue.Dequeue()
nextOrder.ProcessorName.ProcessOrder(game, entity)

problem with this implementation is that the OrderableProcessor needs to be a full class instead of being static. so it'll need to be created by the UI when the ui creates the order. not sure I like this. 
 



