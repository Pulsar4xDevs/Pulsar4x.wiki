### Unit Tests

Pulsar4x uses [Nunit](http://www.nunit.org/) (version 3.x) for unit tests.

##### Setup:

* If you're on Windows, install the [NUnit3 Test Adapter Extension](https://visualstudiogallery.msdn.microsoft.com/0da0f6bd-9bb6-4ae3-87a8-537788622f2d).
* Clean your solution and make sure the setting for build type (x86/x64) matches the test settings default processor architecture.  On the right hand side, the `Test Explorer` windows should populate with the unit tests.
* If you're on the ECS development branch, copy the `\Pulsar4X\Pulsar4X.ECSLib\Data` folder to: `\Pulsar4X\Data`.  This is currently hardcoded right now in `StaticDataManager.cs` requiring the folder copy.