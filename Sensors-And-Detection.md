# Sensors And Detection

## Emissions:

Some Entities emit an EM signature which consists of one (or more? - capability is there but I may remove it)
triangular waveforms. the data for a waveform consists of:
`double WavelengthAverage_nm;`
`double WavelengthMin_nm;`
`double WavelengthMax_nm;`

names should give a good indication of what they do,
except possibly for WavelengthAverage_nm which I may rename,
it's really the wavelength that has the highest magnitude.
These are stored in `SensorProfileDB.EmittedEMSpectra` as a `Dictionary<EMWaveForm, double>`
the value is the magnitude of the signal.
Note that because we store the WavelenghtMin and WavelengthMax, note that the waveform does not have to be an Isosceles triangle.

### Changing Emmissions
for entities which will change the emission magnitude, change the value of
`SensorProfileDB.EmittedEMSpectra[EMWaveForm]` in the SensorProfile

## Reflections:
Entities can also reflect emissions from other entities, this is somewhat expensive to do
so currently it only gets calculated if the last time it was calculated is more than 30min
or the position from last time it was calculated is > 0.1Au
these numbers may need tweaking in the future.
it is stored in `SensorProfileDB.ReflectedEMSpectra`

## Detecting An Emission
If an entity has the SensorReceverAtbDB it can detect entities that are emitting or reflecting.
Like emitters, SensorRecevers also have an EMWaveForm.
this EMWaveForm defines the ideal waveform that the sensor can detect.
if the emission waveform falls outside the receivers detection capability then it doesn't get detected.
note that the SensorReceverAtbDB takes variables in the init to create an Isosceles triangle for the 
there are two values that are important to a detection:
SignalStrength_kW and SignalQuality

when a receiver is attempting to detect an emitter, the processor first adjusts
the signal, attenuating it for distance.
after that, it checks if the SignalStrength_kW falls into the capability of the receiver.
if so, it then calculates the actual received SignalStrength, and the Distortion.
the SignalQuality is then calculated as a percentage, using the difference between the peak signal wavelength (WavelengthAverage_nm) and the maximum wavelength (WavelengthMax_nm)
and the Distortion.
Note that Distortion gets a 2 * penalty if the peak signal falls outside the receivers capability.

An ideal detection looks like this:  
![](https://github.com/Pulsar4xDevs/Pulsar4x/blob/ECS-CrossPlatform/doc/IdealDetection.png)  
![](https://github.com/Pulsar4xDevs/Pulsar4x/blob/ECS-CrossPlatform/doc/IdealDetails.png)  
An less ideal but not too bad looks like this:  
![](https://github.com/Pulsar4xDevs/Pulsar4x/blob/ECS-CrossPlatform/doc/AvgQualityDetection.png)  
A poor quality detection looks like this:  
![](https://github.com/Pulsar4xDevs/Pulsar4x/blob/ECS-CrossPlatform/doc/PoorQualityDetection.png)  

Position and movement accuracy is entirely based off the SignalStrength.
Quality is (will be) used for more detailed information, such as mass, total thrust, component info etc.
Resolution is also currently unused, but will eventually be used to help differentiate between multiple ships in close proximity, differentiating between components, etc.