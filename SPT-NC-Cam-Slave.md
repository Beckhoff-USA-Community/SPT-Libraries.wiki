- [Overview](#overview)
- [Class Diagram](#class-diagram)
- [Interfaces](#interfaces)
  * [I_CamSlaveAxis](#i-camslaveaxis)
    + [Properties](#properties)
    + [Methods](#methods)
- [Function Blocks](#function-blocks)
  * [FB_CamSlaveAxis](#fb-camslaveaxis)
    + [Notes](#notes)
    + [Examples](#examples)
- [DUTs](#duts)
  * [ST_CamParameters](#st-camparameters)
  * [ST_CamPoints](#st-campoints)
  * [E_CamSyncMode](#e-camsyncmode)
- [Changelog](#changelog)
# Overview
NC axis wrapper function block including basic Camming features.  This function block can be used without any PackML-related functions and does not by itself implement any of the component model interfaces.  Use `FB_Component_CamSlaveAxis` for PackML-based projects.

Extends `FB_BasicAxis` and thus can be used in exactly the same way for non-gearing functions.

# Class Diagram
[![](https://mermaid.ink/img/pako:eNqlVNtqg0AQ_ZVln1qa5AMkCNEoCLmhBvoghOm6SaS6Bi-lIc2_d1ddXaOF0uqLM-ecueyMe8MkDSnWMIkhz5cRnDJIAhYwxB_nYF5JHBHbQNPpl85tA3JqGzVqG42JZjMFFFBL6OtbxRBvQki7q4ALIrL4jHJZQisRaeq3q0alKuFHKF3NtUPpGRIvhg-qJlVosvI-S-9FH2fJHhWfzFqd_gN2qyHxzOcOK2h2BEJ1vXO_GNvtCjnMuzKieF3LtlxrY1rI36LFq-MduAetIechfqJ5vsi9Az59ymk56lmKar90Nj5yS8YidvLhLaYKuHKtxQqJcnapIqrKNM_ATnTNt-3p-QGyIxZWbXPVOFhHHGBeAVlhpuUl5kHRGCiUA9n-EkJBq-Ildu82Sc6inWZvEN7ORxsTCb8cxbiWr_lAKNzIv16oqu3Nv1nY3ylVbftv_Un637ztQSld4QlOaJZAFPLrpQoc4OJMExpgjX-GkL0HOGB3zoOySMWksFZkJZ3gshpQcxth7QhxTu_fktJk2A?type=png)](https://mermaid.live/edit#pako:eNqlVNtqg0AQ_ZVln1qa5AMkCNEoCLmhBvoghOm6SaS6Bi-lIc2_d1ddXaOF0uqLM-ecueyMe8MkDSnWMIkhz5cRnDJIAhYwxB_nYF5JHBHbQNPpl85tA3JqGzVqG42JZjMFFFBL6OtbxRBvQki7q4ALIrL4jHJZQisRaeq3q0alKuFHKF3NtUPpGRIvhg-qJlVosvI-S-9FH2fJHhWfzFqd_gN2qyHxzOcOK2h2BEJ1vXO_GNvtCjnMuzKieF3LtlxrY1rI36LFq-MduAetIechfqJ5vsi9Az59ymk56lmKar90Nj5yS8YidvLhLaYKuHKtxQqJcnapIqrKNM_ATnTNt-3p-QGyIxZWbXPVOFhHHGBeAVlhpuUl5kHRGCiUA9n-EkJBq-Ildu82Sc6inWZvEN7ORxsTCb8cxbiWr_lAKNzIv16oqu3Nv1nY3ylVbftv_Un637ztQSld4QlOaJZAFPLrpQoc4OJMExpgjX-GkL0HOGB3zoOySMWksFZkJZ3gshpQcxth7QhxTu_fktJk2A)

---
# Interfaces
## I_CamSlaveAxis
(extends `I_BasicAxis`)

Defines basic required functionality for a basic NC axis plus camming functions.

### Properties
|**Property**|**Type**|**Access**|**Description**|
|--|--|--|--|
|Master|REFERENCE TO AXIS_REF|RW|Get/Set the master axis|
|CamParameters|REFERENCE TO ST_CamParameters|RW|Get/Set the parameter structure for cam definition, options, etc.  **MUST BE SET USING REF=**|
|RunningTable|UDINT|RO|Returns the index within `CamParameters.CamTable` is currently running|
|SyncPos|LREAL|RO|Returns the slave position that corresponds to either the current master position (`FindSyncPos()`) or a specified master position (`FindSlavePosition()`), depending on which method was called|
|InSync|BOOL|RO|Get synchronization status of this axis|

### Methods
|**Method**|**Return Type**|**Access**|**Description**|
|--|--|--|--|
|ChangeMode|BOOL|PUBLIC|Establish coupling with master axes|
|FindSlavePos|BOOL|PUBLIC|Loads a cam table and reports the corresponding slave position (via `SyncPos`) when the master is at `CamParameters.MasterPos`|
|FindSyncPos|BOOL|PUBLIC|Loads a cam table and reports the corresponding slave position (via `SyncPos`) according to the master's current position|
|StartCouple|BOOL|PUBLIC|Couple the slave to the master without performing any sync move|
|StartSync|BOOL|PUBLIC|Couple the slave to the master after performing an initial synchronization move to align the slave with the current master position|
|UpdateTable|BOOL|PUBLIC|Online update of the current cam's point definitions|

---
# Function Blocks
## FB_CamSlaveAxis
(extends `FB_BasicAxis`, implements `I_CamSlaveAxis`)

Complete implementation of I_CamSlaveAxis.  For use as a PackML component, use `FB_Component_CamSlaveAxis`.

### Notes
- See `FB_BasicAxis` for documentation of base motion functions
- `CamParameters.CamTable[]` holds cam definition data for 1 to `Parameters_NCCamAxis.CAM_SLAVE_AXIS_TABLES` cam tables
- Each instance of `ST_CamPoints` holds 1 to `1..Parameters_NCCamAxis.CAM_SLAVE_AXIS_MAX_CAM_POINTS` of `MC_MotionFunctionPoints` (see [Infosys](https://infosys.beckhoff.com/english.php?content=../content/1033/tcplclibmc2_camming/460448267.html&id=))
- Once a slave is coupled to its master, `CamParameters.TableSelect` specifies which `CamParameters.CamTable[]` is to be run.  The switch-out happens automatically and according to `CamParameters.ChangeOptions`.  **The default behavior is an instantaneous switch**
- Update `CamParameters.ChangeOptions` and use `ChangeMode()` to modify this behavior
- Table data of the currently running cam can be updated on the fly using `UpdateTable()` after updating `CamParameters.CamTable[]`.  Same online change behavior mentioned above applies.

### Examples
**Hello, Camming!**
````
CamParameters.CamTableId                              := Slave.Axis.NcToPlc.AxisId;

//Table 1
CamParameters.CamTable[1].NumberOfPoints              := 3;
CamParameters.CamTable[1].Points[1].PointIndex        := 1;
CamParameters.CamTable[1].Points[1].FunctionType      := MC_MotionFunctionType.MOTIONFUNCTYPE_POLYNOM5;
CamParameters.CamTable[1].Points[1].PointType         := MC_MotionPointType.MOTIONPOINTTYPE_REST;
CamParameters.CamTable[1].Points[1].RelIndexNextPoint := 1;
CamParameters.CamTable[1].Points[1].MasterPos         := 0.0;
CamParameters.CamTable[1].Points[1].SlavePos          := 0.0;
CamParameters.CamTable[1].Points[2].PointIndex        := 2;
CamParameters.CamTable[1].Points[2].FunctionType      := MC_MotionFunctionType.MOTIONFUNCTYPE_POLYNOM5;
CamParameters.CamTable[1].Points[2].PointType         := MC_MotionPointType.MOTIONPOINTTYPE_TURN;
CamParameters.CamTable[1].Points[2].RelIndexNextPoint := 1;
CamParameters.CamTable[1].Points[2].MasterPos         := 180.0;
CamParameters.CamTable[1].Points[2].SlavePos          := 100.0;
CamParameters.CamTable[1].Points[3].PointIndex        := 3;
CamParameters.CamTable[1].Points[3].FunctionType      := MC_MotionFunctionType.MOTIONFUNCTYPE_POLYNOM5;
CamParameters.CamTable[1].Points[3].PointType         := MC_MotionPointType.MOTIONPOINTTYPE_REST;
CamParameters.CamTable[1].Points[3].RelIndexNextPoint := 0;
CamParameters.CamTable[1].Points[3].MasterPos         := 360.0;
CamParameters.CamTable[1].Points[3].SlavePos          := 0.0;
CamParameters.CamTable[1].NumberOfPoints              := 3;
````
**Result**
![image](https://user-images.githubusercontent.com/18381949/205325840-aa7d7789-111e-4469-8a38-f3ea78f06312.png)

**Coupling above table**
````
CASE SequenceState OF
    10:
        IF Master.Enable() THEN
            SequenceState := 11;
        END_IF
    11:
        IF Slave.Enable() THEN
            SequenceState := 12;
        END_IF
    12:
        IF Master.Enabled AND Slave.Enabled THEN
            SequenceState := 20;
        END_IF
    20:
        IF Slave.StartSync() THEN
            SequenceState := 21;
        END_IF
    21:
        IF Slave.InSync THEN
            SequenceState := 22;
        END_IF
	
    22:
        IF Master.MoveVelocity(100, FALSE) THEN
            SequenceState := 23;
        END_IF
END_CASE
````
**Result**
![image](https://user-images.githubusercontent.com/18381949/205325871-2329f37e-1a8a-4aea-a154-429391be1379.png)

**Update Online Change Mode**
````
CamParameters.ChangeOptions.ActivationMode := MC_CAMACTIVATION_NEXTCYCLE;

IF Slave.ChangeMode() THEN
	SequenceState := 0;
END_IF
````

**Change Current Table Point Data**
````
CamParameters.CamTable[1].Points[2].SlavePos          := 250.0;

IF Slave.UpdateTable() THEN
	SequenceState := 51;
END_IF
````
**Result**
![image](https://user-images.githubusercontent.com/18381949/205325899-d296e609-8990-40ce-b826-943a97c76862.png)

**Change To Different Table**
````
CamParameters.TableSelect := 2;
IF Slave.RunningTable = 2 THEN
	SequenceState := 0;
END_IF
````

**Result**
![image](https://user-images.githubusercontent.com/18381949/205325922-4556f6b0-74c1-4d30-811d-b1322983508a.png)

**Pre-Couple Sync Behavior**
- `StartSync()` is called
- Correct slave position according to current master position is looked up using `MC_ReadCamTableSlaveDynamics`
- `MC_MoveModulo` is performed on Slave to bring into sync with master according to cam
- `MC_CamIn` is executed--slave is now coupled
![image](https://user-images.githubusercontent.com/18381949/205326027-e588d0e7-3855-48c0-aee3-9e915264fff8.png)

**Manually Positioning Slave Prior to Coupling**
It is possible that you might want to control the pre-couple synchronization move of the slave on your own.  Use `FindSyncPos()` or `FindSlavePos()` to do this.  After looking up the sync position and manually moving slave axis, use `StartCouple()` instead of `StartSync()`.

**FindSyncPos() Result**
![image](https://user-images.githubusercontent.com/18381949/205326006-5f90a428-02db-4027-bbf2-0216fc8c7f0a.png)

**FindSlavePos() Use**
![image](https://user-images.githubusercontent.com/18381949/205326039-10d0772e-d2ae-4a49-b14d-d01fa7bfcdbb.png)


# DUTs
## ST_CamParameters
````
TYPE ST_CamParameters :
    STRUCT
        // Table Must Be Constructed of Motion Functions
        MasterPos     : LREAL         := 0.1;                                    // Position of Master For Which Corresponding Slave Position Is Found For
        SyncMode      : E_CamSyncMode := E_CamSyncMode.eCamSyncMode_ShortestWay; // Specifies Which Direction Slave Moves To Synchronize With the Master
        SyncWindow    : LREAL         := 10.0;                                   // Used In Conjunction With Sync Mode
        SyncVelocity  : LREAL         := 10.0;                                   // Used When Slave Moves To Synchronization Position
        SyncAccel     : LREAL         := 100.0;                                  // Used When Slave Moves To Synchronization Position
        SyncDecel     : LREAL         := 100.0;                                  // Used When Slave Moves To Synchronization Position
        SyncJerk      : LREAL         := 1000.0;                                 // Used When Slave Moves To Synchronization Position
        TableSelect   : UDINT         := 1;                                      // Selects Which of Five Cam Tables To Use
        CamTableId    : MC_CAM_ID     := 1;                                      // Make Sure All Your Id's are Unique
        CamTable      : ARRAY[1..Parameters_NCCamAxis.CAM_SLAVE_AXIS_TABLES] OF ST_CamPoints;
        Periodic      : BOOL         := TRUE;
        MasterOffset  : LREAL        := 0.0;
        SlaveOffset   : LREAL        := 0.0;
        MasterScaling : LREAL        := 1.0;
        SlaveScaling  : LREAL        := 1.0;
        StartMode     : MC_StartMode := MC_STARTMODE_ABSOLUTE;
        BufferMode    : MC_BufferMode;
        CamInOptions  : ST_CamInOptions;
        ChangeOptions : ST_CamInOptions; // Used for MC_SetCamOnlineChangeMode; Change Mode is Set After Cam In
    END_STRUCT
END_TYPE
ST_CamParameters
````

## ST_CamPoints
````
TYPE ST_CamPoints :
    STRUCT
        Points         : ARRAY[1..Parameters_NCCamAxis.CAM_SLAVE_AXIS_MAX_CAM_POINTS] OF MC_MotionFunctionPoint; // Array of Points 
        NumberOfPoints : DINT;                                                                                   // Quantity of Points 
    END_STRUCT
END_TYPE
````

## E_CamSyncMode
When `StartSync()` is called, a modulo move will be performed to position the slave according to the selected cam table.  `ST_CamParameters.SyncMode` specifies how this move should be executed.
````
TYPE E_CamSyncMode : (
        eCamSyncMode_ShortestWay    := 0, // Move the Shortest Distance
        eCamSyncMode_Forward        := 1, // Move Only in the Forward Direction
        eCamSyncMode_Reverse        := 2, // Move Only in the Reverse Direction
        eCamSyncMode_Window_Forward := 3, // Move Shortest Distance If In Window Else Move Forward
        eCamSyncMode_Window_Reverse := 4  // Move Shortest Distance If In Window Else Move Reverse
    );
END_TYPE
````



# Changelog

**3.0.0**
- Initial release
