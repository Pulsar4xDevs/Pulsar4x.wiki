## Issues #

Currently the biggest issue is finding the best way to update the UI to changes in the ECSLib.
how we're doing it now is probably not the best, ie refreshing everything in the ui each tick, instead of just refreshing stuff that has changed, one instance where it's a problem is where we have lists of items, or lists of lists. 
since iterating through and recreating the ui object each frame takes way too long. 
ideally I'd like to have a system where the ui is notified of changes that happen in the ECSLib, maybe a system similar to how WPF updates the view from the viewmodel. in a MVVM design...