This page could use some formating love.
Origionaly, the ManagerSubpulses  resided in the StarSystem class, this has now been moved to the EntityManager.
This makes it a little easier to get a given entities subpulse  (by myEntity.Manager.ManagerSubpulses)

This is a fairly complex system since each game 'tick' can be a variable length of time, this is a feature that was inherited from aurora which worked fairly well there. this allows the game to progress fairly quickly from the players point of view during long boring economy/industry building and slow ship movement phases of the game, while subpulse interupts allow events to happen when they need to.

Some of this info will change a little once the message pump has been completed - mostly how the ui gets notified of date changes. 

# The Gameloop has three classes.

### TimeLoop:
TimeLoop.cs:
 https://github.com/Pulsar4xDevs/Pulsar4x/blob/ECS-CrossPlatform/Pulsar4X/Pulsar4X.ECSLib/TimeLoop.cs
This is the primary loop / pulse. - maybe look at renaming it to something else.

### The ManagerSubPulse:
ManagerSubPulse.cs: https://github.com/Pulsar4xDevs/Pulsar4x/blob/ECS-CrossPlatform/Pulsar4X/Pulsar4X.ECSLib/ManagerSubPulse.cs
This handles the pulses on each star system, each entity manager has one.

### The PulseActionDictionary:  
https://github.com/Pulsar4xDevs/Pulsar4x/blob/ECS-CrossPlatform/Pulsar4X/Pulsar4X.ECSLib/Processors/ActionDelegateEnum.cs
This class primarly exsists due to delegates being close to impossible to serialise. it basicaly converts an enum(which can be serialised) into a function call.
possibly in the future we can get rid of this class by having processors inherit from a common interface or abstract class.

## The TimeLoop
This is responsible for running the pulses at a given rate if running continuously   
The length of the ticks can be changed using (TimeSpan) Ticklength Property  
The Frequency of the ticks can be changed using (TimeSpan) TickFrequency Property  
there is also TimeMultiplier which multiplies the TickFrequency, this function is possibly redundant.

The Master pulse checks for any InterSystem interrupts, runs any processors relevant to that interrupt (probably a system jump), then runs (in parallel) each System's ManagerSubpulses. (getting them from the ``TimeLoop._game.Systems[].EntityManager.ManagerSubpulse``)
Once all the ManagerSubpulses have completed it updates the (DateTime) GameGlobalDateTime Property which fires the GameGlobalDateChangedEvent.
This event can be listened to for updating the UI.
After this  has been completed, if the timespan is less than the Ticklength, it'll repeat the process. otherwise it'll wait for the TickFrequency.

## The ManagerSubpulses
Are very similar and work nearly exactly the same as the above:
* Checks for SystemInterupts,
* Runs the movement processor on any entity with a PropulsionDB,
* Processors relevant to the interrupt (if any),   
* Updates the SystemLocalDateTime, which fires the SystemDateChangedEvent (which can be subscribed to for ui updates)
* Repeats the process till the SystemLocalDateTime is at the target DateTime given to it by the TimeLoop.

## Threading:
### UI tend to need to be run on a single thread,
TimeLoop and ManagerSubpulses both have code so that the master(UI) thread can subscribe to the GameGlobalDateTime and SystemLocalDateTime events, and these events will be marshalled to the master(UI) thread by the TimeLoop or System
Subpulse code, you shouldn't need to worry about it in the UI. note that this will only happen if the Game.SynchContext != null, if it is null, the event will not be marshalled and will run on the thread that fired it.
The InterSystemJumpProcessor will create an InterSystemInterupt on the Timeloop, causing systems to be in synch for these events.

### In the game:
The TimeLoop processes each Starsystem's EntityManager's subpulse in parallel if this is enabled in game settings.
there are few instances when starsystems interact and need to be in synch timewise with each other, the primary reason when this would be a problem is when ships jump from one system to another. This is handled by an InterSystemInterupt in the TimeLoop, which causes all systems to be in timestep at that point in time.

## Interupts:
interupts in this context are a delegate linked to a DateTime, there are currently three types of Interupt:
### Fist:   
InterSystemInterupt which can be added via the TimeLoop.AddSystemInteractionInterupt. currently there are only two delegates that use this, InterSystemJumpProcessor.JumpOut and InterSystemJumpProcessor.JumpIn see the InterSystemJumpProcessor.SetJump for an example.
### Second:  
SystemInterupts on the ManagerSubpulses and added via SystemSubpulses.AddSystemInterupt
this interrupt relies on the processor to find the relevant entities, typically by using  starSystem.SystemManager.GetAllEntitiesWithDataBlob<>
See the EconProcessor and OrbitProcessors for examples. note that because these run repeatedly, the processors re-add themselves to the ManagerSubpulses as an interrupt when they're run.
### Third:  
EntityInterupts again on the ManagerSubpulses and is added via ManagerSubpulses.AddEntityInterupt
these are entity specific and will run a given process on a given entity on the given date.

Interrupts are added using an enum which is linked to a processor in *ActionDelegateEnum.cs*
to add a processor so it can be used as an interupt, first add an enum for it in the PulseActionEnum, then link the enum to the processor in the EnumProcessorMap dictionary. note that you are restricted in the info you can pass into the processor. if you need to pass something else, first consider adding a datablob to the relevant entity and getting the data that way, if that is not going to work then discuss it with the team. ie if it's something that will regularly be used across multiple processors and doesn't make sense in a datablob, we might consider adding another [threadstatic] field.
