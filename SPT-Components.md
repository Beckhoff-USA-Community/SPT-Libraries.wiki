- [Overview](#overview)
- [Motion Control](#motion-control)
  * [FB_Component_BasicAxis](#fb-component-basicaxis)
  * [FB_Component_BasicSlaveAxis](#fb-component-basicslaveaxis)
  * [FB_Component_CamSlaveAxis](#fb-component-camslaveaxis)
- [Sensors](#sensors)
  * [I_DigitalSensorBase](#i-digitalsensorbase)
    + [Properties](#properties)
  * [FB_DigitalSensor](#fb-digitalsensor)
  * [DUTs](#duts)
    + [E_DebounceMode](#e-debouncemode)
    + [E_SensorSimulationMode](#e-sensorsimulationmode)
- [Changelog](#changelog)

# Overview
Collection of function blocks implementing `I_ComponentBase` for use in PackML-based projects.  All components follow the pattern laid out in [HMI DUT Pattern](/SPT-Application-Framework/HMI-DUT-pattern).

# Motion Control
## FB_Component_BasicAxis
````
FUNCTION_BLOCK FB_Component_BasicAxis EXTENDS FB_ComponentBase IMPLEMENTS I_BasicAxis
````

Wrapper function block adding `I_ComponentBase` properties and methods to `FB_BasicAxis`.  All motion method calls have the same signature as `FB_BasicAxis`.
**See also:**
- [SPT Component Base](/SPT-Application-Framework/Framework-Libraries/SPT-Components-Base)
- [SPT NC Axis](/SPT-Application-Framework/Framework-Libraries/SPT-NC-Axis)

## FB_Component_BasicSlaveAxis
````
FUNCTION_BLOCK FB_Component_BasicSlaveAxis EXTENDS FB_ComponentBase IMPLEMENTS I_BasicAxis
````

Wrapper function block adding `I_ComponentBase` properties and methods to `FB_BasicSlaveAxis`.  All motion method calls have the same signature as `FB_BasicAxis` and `FB_BasicSlaveAxis`.
**See also:**
- [SPT Component Base](/SPT-Application-Framework/Framework-Libraries/SPT-Components-Base)
- [SPT NC Axis](/SPT-Application-Framework/Framework-Libraries/SPT-NC-Axis)
- [SPT NC Basic Slave](/SPT-Application-Framework/Framework-Libraries/SPT-NC-Basic-Slave)

## FB_Component_CamSlaveAxis
````
FUNCTION_BLOCK FB_Component_CamSlaveAxis EXTENDS FB_ComponentBase IMPLEMENTS I_CamSlaveAxis
````

Wrapper function block adding `I_ComponentBase` properties and methods to `FB_CamSlaveAxis`.  All motion method calls have the same signature as `FB_BasicAxis` and `FB_CamSlaveAxis`.
**See also:**
- [SPT Component Base](/SPT-Application-Framework/Framework-Libraries/SPT-Components-Base)
- [SPT NC Axis](/SPT-Application-Framework/Framework-Libraries/SPT-NC-Axis)
- [SPT NC Cam Slave](/SPT-Application-Framework/Framework-Libraries/SPT-NC-Cam-Slave)

# Sensors
## I_DigitalSensorBase
[![](https://mermaid.ink/img/pako:eNptUcFqg0AQ_RWZayWo0RiXEGgwB6Ehh-RUhDDVSbpUd2VdQ9Pgv3fV0JjQ2cPOvDfMm317hUzmBAyyAus65nhSWKZiOJaJHreSQ8xPXGOxI1FLtcKargPfxWKRCE3qiBktl3f4ZX2I6UM2IqONEbHGxahrn2zWf9yel2Nutd2-WYk4k9KUP-M7XjYFai5FIqpGPwgPe947-gUey-cVOunXTPPzv0wicMS1g0FgQ0mqRJ4bB3tDUtCfZJ4AzKQ5qq8UUtGaPmy03F1EBkyrhmxoqhw13QwHdsSiNmiFAtgVvoH54SRwp8HMcaZR4Ll-ZMMFmOtFk2k4c_0w8jw3DGetDT9SmgHOZO6GwbzjnCDy_bnXT3vvyUGScq6l2tz-u7vaX3vRnC4)](https://mermaid.live/edit#pako:eNptUcFqg0AQ_RWZayWo0RiXEGgwB6Ehh-RUhDDVSbpUd2VdQ9Pgv3fV0JjQ2cPOvDfMm317hUzmBAyyAus65nhSWKZiOJaJHreSQ8xPXGOxI1FLtcKargPfxWKRCE3qiBktl3f4ZX2I6UM2IqONEbHGxahrn2zWf9yel2Nutd2-WYk4k9KUP-M7XjYFai5FIqpGPwgPe947-gUey-cVOunXTPPzv0wicMS1g0FgQ0mqRJ4bB3tDUtCfZJ4AzKQ5qq8UUtGaPmy03F1EBkyrhmxoqhw13QwHdsSiNmiFAtgVvoH54SRwp8HMcaZR4Ll-ZMMFmOtFk2k4c_0w8jw3DGetDT9SmgHOZO6GwbzjnCDy_bnXT3vvyUGScq6l2tz-u7vaX3vRnC4)

### Properties
|**Property**|**Type**|**Access**|**Description**|
|--|--|--|--|
|DebounceMode|E_DebounceMode|RW|Get/Set the filter to be applied to sensor input|
|DebounceTime|BOOL|RW|Get/Set filter time to be used by `DebounceMode`|
|Inverted|BOOL|RW|Get/Set if output of sensor should be inverted with respect to its input|
|SimulationInput|BOOL|RW|Get/Set signal to use when component is in simulation mode|
|SimulationMode|E_SensorSimulationMode|RW|Get/Set type of simulation to be used in simulation mode|
|TimeActive|TIME|RO|Get time elapsed since last inactive state|
|TimeInactive|TIME|RO|Get time elapsed since last active state|

## FB_DigitalSensor
````
FUNCTION_BLOCK FB_DigitalSensor EXTENDS FB_ComponentBase IMPLEMENTS I_DigitalSensorBase
````
Basic digital input processor for digital signals.  Includes locally-defined `HardwareInput AT %I* : BOOL` for linking to hardware.

## DUTs
### E_DebounceMode
````
TYPE E_DebounceMode : (
        RawInput,
        SimpleFlickerFilter,
        EdgeDetectFilter,
        MovingAverage
    ) DINT;
END_TYPE
````
### E_SensorSimulationMode
````
TYPE E_SensorSimulationMode : (
        InputDriven, //Follows the state of the SimulationInput property
        Periodic     //Follows a 50% duty cycle at the period specified in ms by SimulationInput);
    );
END_TYPE
````

# Changelog
**3.0.5.1**
- Added properties to FB_Component_BasicSlaveAxis and FB_Component_CamSlaveAxis to support InhibitFeedPositive/InhibitFeedNegative

**3.0.5**
- Added properties to FB_Component_BasicAxis to support InhibitFeedPositive/InhibitFeedNegative

**3.0.4**
- Added display text for CamSlaveAxis events

**3.0.3**
- Added supporting logic for HomeMethod/ResetMethod calls, null pointer checks

**3.0.2**
- Not all event classes were being evaluated for severity

**3.0.1**
- Removed ratio >= 0 validation.  Setting ratio to zero will cause slave to stop without decoupling.

**3.0.0**
- Initial release
