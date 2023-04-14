- [Overview](#overview)
- [Class Diagram](#class-diagram)
- [Interfaces](#interfaces)
  * [I_XPlanarMover](#I_XPlanarMover)
    + [Properties](#properties)
    + [Move Commands](#Move Commands)
  * [I_XPlanarStation](#I_XPlanarStation)
    + [Properties](#properties-1)
    + [Methods](#methods-1)
  * [I_XPlanarTrack](#I_XPlanarTrack)
    + [Properties](#properties-1)
    + [Methods](#methods-1)
- [Function Blocks](#function-blocks)
  * [FB_Component_XPlanar](#FB_Component_XPlanar function block)
    + [Notes](#notes)
    + [Properties](#properties-2)
    + [Methods](#Methods)
 * [Sub Component Function Blocks](#Sub Component Function Blocks)
- [Changelog](#changelog)

# Overview
A modular XPlanar control component function block with minimal overhead built on the XPlanar Standard and XPlanar Utility libraries that can easily scale to custom and/or larger projects.  This function block can be used within the SPT PackML framework or any other architecture.

# Class Diagram
[![](https://mermaid.ink/img/pako:eNqdVm1zokgQ_itTfMpWGUvjJiZ-2CqCZNc7FQ_JVnLnFjUHrZkKzHgDZHWz-e87DIMwiLm684NivzzdPN3TPa9GwEIwRkYQ4SQZE7zhOF5RJD617-Lx7ta3WLxlFGjqPywiTDFH7Pz856dcpQQz9gK8sCdbdH7-CU1aVA171O3-PGnYGrMe0uM4eF7CJhY2Tfi6rhFFqtozrakqqGWKU8JoA0VJ23E0pf56irhj08JYlqP17V8LA4RuHWeKbjMShTLd5OyDprGeIHiWoVo1Holgwb4DbyjHJMF_R9DqaNNc9ZmzbNuqUU5mGHpMWrUZqWRPGUkMF0JIIUgbUVwIcu2RNIGapcUBp2C_CMpq-X-ZTQSTcUZJIHmuNDNGSco4oZsaxj6ISDBlGxKUwrd6XfRSHipyP57MPTSGJCVURpmMS5Vr39muPbds33PQ0vNzx_Ge4pgECar_KR2WnjuZfy7oqGCKCIWQhrAr5XpCopdoiHmIkjTUPSX5FZzGowQ8m7q2OR2JLhAYAehM_8YIlQhnEm2k0HSjKeCXosglVsXHQwcdyR519yVQ0RjqNKg46l8z0nJLSot5FjtrL-M0aZj8k2EO9812Fc2fquzMBUtIjl6mdlsKdJevwFPRO1FOsHJtN2y0Y3HiIsDcisNK3NJUjZn4-k4znu7n9jZVBOqjw4wi9v2PDETn68li6oJIOIHaHFa6Lzg5Fqoji8O9zn0RNB9gkTjNeiPOYZceyqqrTogbratsyQ9oPWKm65qPf_W73Znz1XZ9y7mfe9-Qcyc40V5AcyoL-vBoHZ6bR2XiLzgLQLCrfic0Bb7GAVQWxYC3Ms7FEFLh9Em4gyBLobVoRwtHr9qCw1a09LuzCr0bQN9yOrrNOeONESRlE7pmOvWtQ8liWbmDUXGeirpNgW7Sp4qhYi2XY4rDurUeggpp6OV7A1WPh9Ft-YupOTdd33NN63ffWdiu6U2cuT9zxjZytjNxtymprw7iv9BevzIc2Kmv24rmNtTT-6MejmwP0MVCRKOqZ71gUCZzWP_dBRY3s6SUd2O8k46S8W-IrUtWq72WL-P_DHuoosLUTovqyP-TrJjQpbdC1i5Hkh6jY8TAY0xCcSGV_KyM9AliWBkj8Sh65XllrOibsMNZypZ7GhijlGfQMbJtKLa-ur8aozWOEiHdYmqMXo2dMer3b7rDi5vLi-Fl7-rm6nJw3TH2QjwYdgeDy6vBcNjvD3rD4fVbx_jBmIDodYc9Ibz6eHHZGwwH1x8l3J9SV8SEML84zNT9Of95-wVMkX2E?type=png)](https://mermaid.live/edit#pako:eNqdVm1zokgQ_itTfMpWGUvjJiZ-2CqCZNc7FQ_JVnLnFjUHrZkKzHgDZHWz-e87DIMwiLm684NivzzdPN3TPa9GwEIwRkYQ4SQZE7zhOF5RJD617-Lx7ta3WLxlFGjqPywiTDFH7Pz856dcpQQz9gK8sCdbdH7-CU1aVA171O3-PGnYGrMe0uM4eF7CJhY2Tfi6rhFFqtozrakqqGWKU8JoA0VJ23E0pf56irhj08JYlqP17V8LA4RuHWeKbjMShTLd5OyDprGeIHiWoVo1Holgwb4DbyjHJMF_R9DqaNNc9ZmzbNuqUU5mGHpMWrUZqWRPGUkMF0JIIUgbUVwIcu2RNIGapcUBp2C_CMpq-X-ZTQSTcUZJIHmuNDNGSco4oZsaxj6ISDBlGxKUwrd6XfRSHipyP57MPTSGJCVURpmMS5Vr39muPbds33PQ0vNzx_Ge4pgECar_KR2WnjuZfy7oqGCKCIWQhrAr5XpCopdoiHmIkjTUPSX5FZzGowQ8m7q2OR2JLhAYAehM_8YIlQhnEm2k0HSjKeCXosglVsXHQwcdyR519yVQ0RjqNKg46l8z0nJLSot5FjtrL-M0aZj8k2EO9812Fc2fquzMBUtIjl6mdlsKdJevwFPRO1FOsHJtN2y0Y3HiIsDcisNK3NJUjZn4-k4znu7n9jZVBOqjw4wi9v2PDETn68li6oJIOIHaHFa6Lzg5Fqoji8O9zn0RNB9gkTjNeiPOYZceyqqrTogbratsyQ9oPWKm65qPf_W73Znz1XZ9y7mfe9-Qcyc40V5AcyoL-vBoHZ6bR2XiLzgLQLCrfic0Bb7GAVQWxYC3Ms7FEFLh9Em4gyBLobVoRwtHr9qCw1a09LuzCr0bQN9yOrrNOeONESRlE7pmOvWtQ8liWbmDUXGeirpNgW7Sp4qhYi2XY4rDurUeggpp6OV7A1WPh9Ft-YupOTdd33NN63ffWdiu6U2cuT9zxjZytjNxtymprw7iv9BevzIc2Kmv24rmNtTT-6MejmwP0MVCRKOqZ71gUCZzWP_dBRY3s6SUd2O8k46S8W-IrUtWq72WL-P_DHuoosLUTovqyP-TrJjQpbdC1i5Hkh6jY8TAY0xCcSGV_KyM9AliWBkj8Sh65XllrOibsMNZypZ7GhijlGfQMbJtKLa-ur8aozWOEiHdYmqMXo2dMer3b7rDi5vLi-Fl7-rm6nJw3TH2QjwYdgeDy6vBcNjvD3rD4fVbx_jBmIDodYc9Ibz6eHHZGwwH1x8l3J9SV8SEML84zNT9Of95-wVMkX2E)

# Interfaces
## I_XPlanarMover
Defines required functionality for an XPlanar mover.

### Properties
|**Property**|**Type**|**Access**|**Description**|
|--|--|--|--|
|Destination|I_XPlanarStation|RW|Interface pointer for the next station the mover is going to.|
|MoverDynamics|ST_MoveDynamics|RW|Sturcture for move dynamic vars. Velocity, Accel, Decel, Jerk, CA Gap, etc.|
|MoverID|STRING(13)|RO|BTN that is assigned to the mover|
|MoverIndex|UDINT|RW|Index number of the mover|
|TrackID|UDINT|RW|Index number of the track segment the mover is currently on|
|std|I_XPlanarMoverStandard|RO|Interface to the base library mover functions|

### Move Commands
Built in Mover functions that can be easily called from the application.
|**Method**|**Return Type**|**Access**|**Description**|
|--|--|--|--|
|ClearCmd|BOOL|PUBLIC|Used to externally reset the internal command state machine|
|Disable|BOOL|PUBLIC|Disables the mover|
|Enable|BOOL|PUBLIC|Enables the mover|
|FreeMove|BOOL|PUBLIC|Command the mover to an XY position on the table|
|Index|BOOL|PUBLIC|Command the mover to rotate a fraction of a turn|
|JoinTrack|BOOL|PUBLIC|Join the mover to a specified Track Segment|
|LeaveTrack|BOOL|PUBLIC|Command mover to un-join its current track segment and move to a specified xy position|
|SendToStation|BOOL|PUBLIC|Send the mover to a desired Station|
|Spin|BOOL|PUBLIC|Rotate the mover a specified number of turns|
|SquareUp|BOOL|PUBLIC|Rotate the mover to its nearest quarter angle|
|Tilt|BOOL|PUBLIC|Tilt the mover on the A and B Axis|
|VerticalMove|BOOL|PUBLIC|Raise or lower the mover on the Z Axis|

## I_XPlanarStation
Defines a specified area of a track where a mover is going to be processed.

### Properties
|**Property**|**Type**|**Access**|**Description**|
|--|--|--|--|
|CanReleaseMover|BOOL|WO|Immediate area around the station is blocked, do not release mover|
|CurrentMover|I_XPlanarMover|RO|Interface pointer to mover currently in the station|
|HasMover|BOOL|BOOL|Station is currently occupied by a mover|
|ID|UDINT|RW|Index number of the station|
|MoverReady|BOOL|RO|Mover in station is not busy and ready to command|
|NextStation|I_XPlanarStation|RW|Interface pointer to the next station to send the mover to|
|Positon|REFERENCE TO PositionXYC|RO|Reference to the postition of the station on the XPlanar table|
|StationComplete|BOOL|WO|Bit for an external process to tell the station that processing is complete and send the mover to the next station|
|ProcessInterface|I_Process|WO|Interface pointer for a processing sequence that the mover will perform while in the station|
|AllowQueing|BOOL|WO|Bit to tell the station to bypass checking if the next station is blocked and send the mover anyway (basically allow queuing or not)|
|Size|UDINT|RW|Configured station size in mm (default = 240)|
|Track|I_Track|RW|Interface pointer to the track segment the station resides on. (leave 0 if not using tracks)

### Methods
|**Method**|**Return Type**|**Access**|**Description**|
|--|--|--|--|
|Execute|--|PUBLIC|'Automatic' function of the station.  Watch for a mover to arrive, execute a process if assigned, and send the mover away|
|Reset|BOOL|PUBLIC|Reset the internal state machine of the station|

# I_XPlanarTrack
Defines functionality of a specified track segment

### Properties
|**Property**|**Type**|**Access**|**Description**|
|--|--|--|--|
|Error|BOOL|RO|Bit indicating an error occurred during the build process|
|ErrorInfo|STRING|RO|Description of error that occurred during build process|
|ID|UDINT|RW|Index number of the segment|
|MoverCount|UDINT|RO|Number of movers currently on segment|
|OpMode|MC_PLANAR_TRACK_OPERATION_MODE|RO|Current operating mode of the track segment|
|std|I_TrackStandard|RO|Interface to the base library track functions|
|TrackLength|UDINT|RO|Linear length of track segment in mm|
|TrackTable|REFERENCE_TO FB_TrackTable|RO|Reference to the track table for point configuration|

# FB_Component_XPlanar function block
(extends FB_ComponentBase)
Function block that allows for an implementation of and XPlanar system as a component of a Machine.

## Notes
- The `CyclicLogic()` method should be called every PLC cycle to ensure the XPlanarEnvironment and XPlanarGroup NC objects along with each Movers/Stations/Tracks are cycled properly and statuses updated.  **Called inherently if using SPT Framework**

- The `Initialize()` method sets mover default halt dynamics and sets up all required interfaces pointers and references. **Called inherently if using SPT Framework**

- The `Reset()` method contains and sequence to reset and re-enable faulted movers

- The `CreateEvents()` method should be called before operation to initialize configured Event Logger events **Called inherently if using SPT Framework**

- The `HMICommunication()`method should be called to update statuses to the HMI **Called inherently if using SPT Framework**

### Properties
|**Property**|**Type**|**Access**|**Description**|
|TileCount|UDINT|RO|Actual tile count of the XPlanar system|
|Xpu|I_TcIoXPlanarProcessingUnit|RO|Access to XPlanar environment and driver functions|  

### Methods
|**Method**|**Return Type**|**Access**|**Description**|
|--|--|--|--|
|Abort|BOOL|PUBLIC|Aborting sequence for immediate halting system and disabling movers| 
|BuildTracks|BOOL|PUBLIC|Sequence for initializing all configured track segments|
|CheckMovers|BOOL|PUBLIC|Method that can be called to check all valid movers and raise an alarm if a lost mover is detected|
|CheckTilePower|BOOL|PUBLIC|Method that can be called to check DC Link voltage for all tiles and will raise an alarm if not ok|
|EnableGroup|BOOL|PUBLIC|Method used to Enable the XPlanar Group|
|EnableMovers|BOOL|PUBLIC|Method used to Enable all movers with the option of adding them to the XPlanar Group|
|EnableTracks|BOOL|PUBLIC|Method used to Enable all track segments with the option of adding them to the XPlanar Group|
|MoverRedetect|BOOL|PUBLIC|Method used to perform a mover redetect|
|Recover|BOOL|PUBLIC|Method to cylce through the prepare sequence of each station|
|Reset|--|--|--|

# Interface Properties (ip)
Arrays of Mover, Track Segment, and Station interfaces for use within the application.
|**Property**|**Type**|**Access**|**Description**|
|--|--|--|--| 
|Movers|ARRAY[1..Tc3_XPlanarStandard.Params_XPlanar.moverCount] of I_XPlanarMover|RO|Access to mover interfaces for higher level objects|
|Stations|ARRAY[1..Tc3_XPlanarStandard.Params_XPlanar.maxNumStations] of I_XPlanarStation|RO|Access to station interfaces for higher level objects|
|Tracks|ARRAY[1..Tc3_XPlanarStandard.Params_XPlanar.maxTrackCount] of I_XPlanarTrack|RO|Access to track interfaces for higher level objects|

# Sub Component Function Blocks
## FB_XPlanarMover
Complete implementation of I_XPlanarMover for control of an XPlanar mover.

### Notes
- The `CyclicLogic()` method is inherently called by the FB_XPlanar parent object and ensures the NC object is cycled properly and updates the component busy flag

- The `Reset()` method should be called to clear any mover faults

### HMICommunication method
The `HMICommunication()` method should be called to update status of the mover to the HMI. **Called inherently if using SPT Framework**


## FB_XPlanarStation
Complete implementation of I_Station for configuring and controlling a processing point on the XPlanar table.

### Notes
- The `Recover()` method is called by the recovery sequence of the FB_XPlanar parent object and if a mover is in the 'bubble' of the station it will be brought center and joined to the defined track segment of the station (if applicable).

- The `CyclicLogic()` method is inherently called by the FB_XPlanar sum up component and continually monitors for a mover to arrive.  
- As movers pass through the `HasMover` flag will set, if a mover enters the station and stops the `MoverReady` flag will be set.


## FB_XPlanarTrackSegment
Complete implementation of I_Track for configuring and building planar track segments in NC

### Notes
- The `CyclicLogic()` method is inherently called by the FB_XPlanar parent object and ensures the NC object is cycled properly.

- The `Build()` method is called by the Build Tracks sequence of the FB_XPlanar parent object and checks the point configuration and initializes the segment with its linked NC group.

