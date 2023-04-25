- [Overview](#overview)
- [Class Diagram](#class-diagram)
  * [Basic Axis](#basic-axis)
  * [Basic Slave](#basic-slave)
  * [Cam Slave](#cam-slave)
- [Interfaces](#interfaces)
  * [I_BasicAxis](#i-basicaxis)
    + [Properties](#properties)
      - [Dynamics](#dynamics)
      - [Feedback](#feedback)
      - [Status](#status)
    + [Methods](#methods)
  * [I_BasicSlaveAxis](#i-basicslaveaxis)
    + [Properties](#properties-1)
    + [Methods](#methods-1)
  * [I_MotionSequence](#i-motionsequence)
    + [Properties](#properties-2)
    + [Methods](#methods-2)
- [Function Blocks](#function-blocks)
  * [FB_BasicAxis](#fb-basicaxis)
    + [Notes](#notes)
    + [Properties](#properties-3)
      - [Axis](#axis)
      - [HomeMethod](#homemethod)
      - [ResetMethod](#resetmethod)
    + [Examples](#examples)
  * [FB_BasicSlaveAxis](#fb-basicslaveaxis)
    + [Notes](#notes-1)
    + [Examples](#examples-1)
  * [FB_HomeRoutine_HardStop](#fb-homeroutine-hardstop)
    + [Properties](#properties-4)
  * [FB_HomeRoutine_SetPosition](#fb-homeroutine-setposition)
    + [Properties](#properties-5)
  * [FB_HomeRoutine_SetZeroHere](#fb-homeroutine-setzerohere)
- [DUTs](#duts)
  * [ST_StepBlockLagBasedParameters](#st-stepblocklagbasedparameters)
  * [FB_ResetRoutine_CoEDrive](#fb-resetroutine-coedrive)
  * [FB_ResetRoutine_SoEDrive](#fb-resetroutine-soedrive)
  * [ST_CamParameters](#st-camparameters)
  * [ST_CamPoints](#st-campoints)
  * [E_CamSyncMode](#e-camsyncmode)
- [Changelog](#changelog)

# Overview
General-purpose NC axis wrapper function block.  This function block can be used without any PackML-related functions and does not by itself implement any of the component model interfaces.  Use FB_Component_BasicAxis for PackML-based projects.

# Class Diagram
## Basic Axis
[![](https://mermaid.ink/img/pako:eNqdVu1u2jAUfRXLv6hGEaGFQFQhkRI0KigIUDtNSMg4t621EDPHQWUd7z7nk6QJiC5_Yt9z7qfta39gym3ABqYO8bw-I6-CbJbu0kXqG67u99RhdGCi6-u_XTU3iQcDM0IHZjxFtVoGDKCUkNdPNYp4bCKZHyNQCoz23pmXhJCqJG7yHK7mYy4Zd-fw2weXQsLKS2Nqqnr0WODlMs_mng0sk0wJ5Viho7eIFtY9C31E8uC7uxu6EsQLodDtHsXfRjOrN0I9SsEBQYJoC2AfzoBP4HDK5L4APID4VeJH-sQ56y2iTLnHLoDH3PYdfoK04ELV_QR4Mu7E9Ii8FrA5yLOxK_xk4BnsRNSKURKVOZmMkOWStQP2Z_HQLXEXInPJt9ucQuRjsgMhmJ2tyswaWDPr8d5Ciwnq_RjOV0qCop2Vkgpb-TvfwBjkG7fPsWbggSzQwgj7zAtyqlyV51qUBx6L0gf-WkkGg-cqSsamGlsrNVDFBhT_qyi_xgVrY76D3trjji-hkufGpntrLuRUwI5x3yvVj1a3oD2-X_WZABrMUDq62OoMHLXndklUqnqSqApfrJ_srEr-2F6kH65isfTBHitKnwWTYHLuTIlq_6B6TkWlHmynVIDS0aO_WYOIg3gijg_l9r5iK04wY-xQ2iJVC871x_l0gQIxWuy34CVN8pDXS_ryZZp53fzZuKA3Z2-jT-cxOinvQIONelXqML0hvx5r5gL6L-XsBZRbgqWLq3gDYkOYrR4KofEllm-wgSU21NAm6tbAS_egeMSXfL53KTak8KGK_a1NJMTvCmy8EMdT0i1xsfGB37Fxq9ea2k2zVa_fdJoN7bZTxXtsaI1O7UZvabd6p9HQdL11qOI_nCsD9Vpb05ttvdXQmlq93mjrobWfIRi5BJtJLsbxsyb4Hf4Bex2qtA)](https://mermaid.live/edit#pako:eNqdVu1u2jAUfRXLv6hGEaGFQFQhkRI0KigIUDtNSMg4t621EDPHQWUd7z7nk6QJiC5_Yt9z7qfta39gym3ABqYO8bw-I6-CbJbu0kXqG67u99RhdGCi6-u_XTU3iQcDM0IHZjxFtVoGDKCUkNdPNYp4bCKZHyNQCoz23pmXhJCqJG7yHK7mYy4Zd-fw2weXQsLKS2Nqqnr0WODlMs_mng0sk0wJ5Viho7eIFtY9C31E8uC7uxu6EsQLodDtHsXfRjOrN0I9SsEBQYJoC2AfzoBP4HDK5L4APID4VeJH-sQ56y2iTLnHLoDH3PYdfoK04ELV_QR4Mu7E9Ii8FrA5yLOxK_xk4BnsRNSKURKVOZmMkOWStQP2Z_HQLXEXInPJt9ucQuRjsgMhmJ2tyswaWDPr8d5Ciwnq_RjOV0qCop2Vkgpb-TvfwBjkG7fPsWbggSzQwgj7zAtyqlyV51qUBx6L0gf-WkkGg-cqSsamGlsrNVDFBhT_qyi_xgVrY76D3trjji-hkufGpntrLuRUwI5x3yvVj1a3oD2-X_WZABrMUDq62OoMHLXndklUqnqSqApfrJ_srEr-2F6kH65isfTBHitKnwWTYHLuTIlq_6B6TkWlHmynVIDS0aO_WYOIg3gijg_l9r5iK04wY-xQ2iJVC871x_l0gQIxWuy34CVN8pDXS_ryZZp53fzZuKA3Z2-jT-cxOinvQIONelXqML0hvx5r5gL6L-XsBZRbgqWLq3gDYkOYrR4KofEllm-wgSU21NAm6tbAS_egeMSXfL53KTak8KGK_a1NJMTvCmy8EMdT0i1xsfGB37Fxq9ea2k2zVa_fdJoN7bZTxXtsaI1O7UZvabd6p9HQdL11qOI_nCsD9Vpb05ttvdXQmlq93mjrobWfIRi5BJtJLsbxsyb4Hf4Bex2qtA)

## Basic Slave
[![](https://mermaid.ink/img/pako:eNqlVFtvgjAU_ivNedoyJXITIcZEHC4kThb1YVlITAN1I9NiABed87-vgEAdzpitPEC_y_lO2tI9eKFPwABvieP4PsCvEV651KWIDXs-2HnLwBuaqNn86rG5iWMyNHN2aB6nSBA4MqVKwam_dNT5Y4liXnXADIHX3wZx0UJpSWPyp-qGl3Llz0iqnnPgR-J0iT8IH8sJ-Vq8rneS8JuODy7RIj3bhRq7z8l0dLs2TUi0wB7p9Sr4znScEbLpA8ERh06soTWxxgMLzRzUf7anc4agRxyzEuKVOulKnXylTuF0o4nVH6EJToKw3lSNlC6R8iWSy8wWKl0mm97cnoGdTVLgh-p0nexLbUumTzM0HqAULzblvJcd_ZoxhdFstya8l_cVh_g6J-8t_7c_Wf-bWy7UyYq4FBqwItEKBz67drLiLiRvZEVcMNinj6N3F1x6YDq8ScLpjnpgJNGGNGCz9nFCjrcUGAu8jBm6xhSMPWzBUDRBFWW13WrJuiqJit6AHRiipAuy1hYVTZckUdPahwZ8hiEr0BI6oqZ2Uq6l6orSkbJqLxmZRxI_SMLo8XhJpq_DNwRmh7s)](https://mermaid.live/edit#pako:eNqlVFtvgjAU_ivNedoyJXITIcZEHC4kThb1YVlITAN1I9NiABed87-vgEAdzpitPEC_y_lO2tI9eKFPwABvieP4PsCvEV651KWIDXs-2HnLwBuaqNn86rG5iWMyNHN2aB6nSBA4MqVKwam_dNT5Y4liXnXADIHX3wZx0UJpSWPyp-qGl3Llz0iqnnPgR-J0iT8IH8sJ-Vq8rneS8JuODy7RIj3bhRq7z8l0dLs2TUi0wB7p9Sr4znScEbLpA8ERh06soTWxxgMLzRzUf7anc4agRxyzEuKVOulKnXylTuF0o4nVH6EJToKw3lSNlC6R8iWSy8wWKl0mm97cnoGdTVLgh-p0nexLbUumTzM0HqAULzblvJcd_ZoxhdFstya8l_cVh_g6J-8t_7c_Wf-bWy7UyYq4FBqwItEKBz67drLiLiRvZEVcMNinj6N3F1x6YDq8ScLpjnpgJNGGNGCz9nFCjrcUGAu8jBm6xhSMPWzBUDRBFWW13WrJuiqJit6AHRiipAuy1hYVTZckUdPahwZ8hiEr0BI6oqZ2Uq6l6orSkbJqLxmZRxI_SMLo8XhJpq_DNwRmh7s)

## Cam Slave
[![](https://mermaid.ink/img/pako:eNqlVNtqg0AQ_ZVln1qa5AMkCNEoCLmhBvoghOm6SaS6Bi-lIc2_d1ddXaOF0uqLM-ecueyMe8MkDSnWMIkhz5cRnDJIAhYwxB_nYF5JHBHbQNPpl85tA3JqGzVqG42JZjMFFFBL6OtbxRBvQki7q4ALIrL4jHJZQisRaeq3q0alKuFHKF3NtUPpGRIvhg-qJlVosvI-S-9FH2fJHhWfzFqd_gN2qyHxzOcOK2h2BEJ1vXO_GNvtCjnMuzKieF3LtlxrY1rI36LFq-MduAetIechfqJ5vsi9Az59ymk56lmKar90Nj5yS8YidvLhLaYKuHKtxQqJcnapIqrKNM_ATnTNt-3p-QGyIxZWbXPVOFhHHGBeAVlhpuUl5kHRGCiUA9n-EkJBq-Ildu82Sc6inWZvEN7ORxsTCb8cxbiWr_lAKNzIv16oqu3Nv1nY3ylVbftv_Un637ztQSld4QlOaJZAFPLrpQoc4OJMExpgjX-GkL0HOGB3zoOySMWksFZkJZ3gshpQcxth7QhxTu_fktJk2A?type=png)](https://mermaid.live/edit#pako:eNqlVNtqg0AQ_ZVln1qa5AMkCNEoCLmhBvoghOm6SaS6Bi-lIc2_d1ddXaOF0uqLM-ecueyMe8MkDSnWMIkhz5cRnDJIAhYwxB_nYF5JHBHbQNPpl85tA3JqGzVqG42JZjMFFFBL6OtbxRBvQki7q4ALIrL4jHJZQisRaeq3q0alKuFHKF3NtUPpGRIvhg-qJlVosvI-S-9FH2fJHhWfzFqd_gN2qyHxzOcOK2h2BEJ1vXO_GNvtCjnMuzKieF3LtlxrY1rI36LFq-MduAetIechfqJ5vsi9Az59ymk56lmKar90Nj5yS8YidvLhLaYKuHKtxQqJcnapIqrKNM_ATnTNt-3p-QGyIxZWbXPVOFhHHGBeAVlhpuUl5kHRGCiUA9n-EkJBq-Ildu82Sc6inWZvEN7ORxsTCb8cxbiWr_lAKNzIv16oqu3Nv1nY3ylVbftv_Un637ztQSld4QlOaJZAFPLrpQoc4OJMExpgjX-GkL0HOGB3zoOySMWksFZkJZ3gshpQcxth7QhxTu_fktJk2A)



---
# Interfaces
## I_BasicAxis
(extends `I_CyclicFB`)

Defines basic required functionality for a basic NC axis (no coupling--see FB_BasicSlaveAxis/FB_CamSlaveAxis).

### Properties
|**Property**|**Type**|**Access**|**Description**|
|--|--|--|--|
|Axis|REFERENCE TO AXIS_REF|RO|Returns an AXIS_REF for use in external motion functions, etc.|
|Override|LREAL|RW|Get/Set axis override (100.0 = 100%)|
|HomeMethod|I_MotionSequence|WO|Assign a custom homing method|
|ResetMethod|I_MotionSequence|WO|Assign a custom reset method|
|InhibitFeedPositive|BOOL|WO|When TRUE, motion in the positive direction is not allowed|
|InhibitFeedNegative|BOOL|WO|When TRUE, motion in the negative direction is not allowed|

#### Dynamics
|**Property**|**Type**|**Access**|**Description**|
|--|--|--|--|
|Acceleration|LREAL|RW|Get/Set acceleration input to motion functions|
|Deceleration|LREAL|RW|Get/Set deceleration input to motion functions|
|Jerk|LREAL|RW|Get/Set jerk input to motion functions|
|Velocity|LREAL|RW|Get/Set velocity input to motion functions (exception: `MoveVelocity()`)|

#### Feedback
|**Property**|**Type**|**Access**|**Description**|
|--|--|--|--|
|ActualAcceleration|LREAL|RO|Get actual acceleration of axis|
|ActualPosition|LREAL|RO|Get actual position of axis|
|ActualPositionModulo|LREAL|RO|Get actual modulo position of axis|
|ActualTorque|LREAL|RO|Get actual torque of axis|
|ActualVelocity|LREAL|RO|Get actual velocity of axis|
|PositionLag|LREAL|RO|Get position lag of axis|
|SetAcceleration|LREAL|RO|Get setpoint acceleration of axis|
|SetPosition|LREAL|RO|Get setpoint position of axis|
|SetPositionModulo|LREAL|RO|Get setpoint modulo position of axis|
|SetVelocity|LREAL|RO|Get setpoint velocity of axis|

#### Status
|**Property**|**Type**|**Access**|**Description**|
|--|--|--|--|
|Enabled|BOOL|RO|Axis is enabled|
|InPosition|BOOL|RO|Axis is within target position window|
|Stopped|LREAL|BOOL|Axis is not moving|


### Methods
|**Method**|**Return Type**|**Access**|**Description**|
|--|--|--|--|
|Disable|BOOL|PUBLIC|Disable axis|
|Enable|BOOL|PUBLIC|Enable axis|
|Home|BOOL|PUBLIC|Home axis|
|Jog|BOOL|PUBLIC|Jog axis|
|MoveAbsolute|BOOL|PUBLIC|Initiate an absolute move|
|MoveModulo|BOOL|PUBLIC|Initiate a modulo move|
|MoveRelative|BOOL|PUBLIC|Initiate a relative move|
|MoveVelocity|BOOL|PUBLIC|Initiate a continuous velocity move|
|Reset|BOOL|PUBLIC|Reset axis|
|WriteBoolParameter|BOOL|PUBLIC|Write a parameter of type BOOL|
|WriteParameter|BOOL|PUBLIC|Write a parameter of type LREAL|



## I_BasicSlaveAxis
(extends `I_BasicAxis`)

Defines basic required functionality for a basic NC axis plus gearing functions.

### Properties
|**Property**|**Type**|**Access**|**Description**|
|--|--|--|--|
|Master1|REFERENCE TO AXIS_REF|RW|Get/Set the first master axis to couple with|
|Master2|REFERENCE TO AXIS_REF|RW|Get/Set the second master axis to couple with|
|Master3|REFERENCE TO AXIS_REF|RW|Get/Set the third master axis to couple with|
|Master4|REFERENCE TO AXIS_REF|RW|Get/Set the fourth master axis to couple with|
|RatioMaster1|LREAL|RW|Get/Set the coupling ratio of the first master axis|
|RatioMaster2|LREAL|RW|Get/Set the coupling ratio of the second master axis|
|RatioMaster3|LREAL|RW|Get/Set the coupling ratio of the third master axis|
|RatioMaster4|LREAL|RW|Get/Set the coupling ratio of the fourth master axis|
|InGear|LREAL|RO|Get coupling status of this axis|

### Methods
|**Method**|**Return Type**|**Access**|**Description**|
|--|--|--|--|
|GearIn|BOOL|PUBLIC|Establish coupling with master axes|
|GearOut|BOOL|PUBLIC|Release the coupling with master axes|

## I_MotionSequence
(extends `I_BaseFB`)

Defines basic required functionality for external sequence of any sort.


### Properties
|**Property**|**Type**|**Access**|**Description**|
|--|--|--|--|
|Axis|I_BasicAxis|RW|Get/Set axis to be controlled by the sequence|


### Methods
|**Method**|**Return Type**|**Access**|**Description**|
|--|--|--|--|
|Execute|BOOL|PUBLIC|Start the sequence|




---
# Function Blocks
## FB_BasicAxis
(extends `FB_CyclicFB`, implements `I_BasicAxis`)

Complete implementation of I_BasicAxis.  For use as a PackML component, use `FB_Component_BasicAxis`.

### Notes
- The `Initialize()` method checks to see if the underlying AXIS_REF has been linked to an NC axis.  If not, `Initialize()` will not return `TRUE`.
  - This behavior can be inhibited by setting the library parameter `ALLOW_UNLINKED_NC_AXES` to `TRUE`.
- The `Initialize()` method automatically reads all of the axis' NC parameters, which can be accessed via the `NCParameters` property. (TODO: #1560)
- `CyclicLogic()` should be called so that underlying function block calls are made
- `BOOL` return values from command methods should be interpreted as "COMMAND ACCEPTED".  This is **not** "COMMAND COMPLETED".  Monitor the `Busy` property to detect when a command has finished (see example below).
-  Most commands are internally interlocked with `_Busy` such that a command will not be accepted (return `TRUE`) if a command is already in process.  This can be bypassed (move interrupted) by passing `TRUE` to the `AbortPrevious` argument of the move method call.  If the `AbortPrevious` argument is not included in the method signature, this should be interpreted to mean the command will take place immediately. 

### Properties
#### Axis
````PROPERTY Axis : REFERENCE TO AXIS_REF````

Returns a reference to the underlying NC axis for use in other axes or otherwise external motion functions.

**Example**
````
PROGRAM MAIN
VAR
	MyBasicAxis : FB_BasicAxis;
	MyBasicSlaveAxis : FB_BasicSlaveAxis;
	MySlaveAxis : AXIS_REF;
	MC_GearIn : MC_GearIn;
END_VAR

//Mixing basic MC2 and FB_BasicAxis
MC_GearIn(
	Master:= MyBasicAxis.Axis, 
	Slave:= MySlaveAxis, 
	Execute:= TRUE, 
	RatioNumerator:= 1, 
	RatioDenominator:= 1);
	
//Assigning a FB_BasicAxis to an FB_BasicSlaveAxis
MyBasicSlaveAxis.Master1 REF= MyBasicAxis.Axis;
````

#### HomeMethod
````PROPERTY HomeMethod : I_MotionSequence````


You can optionally assign an external sequence of events to occur when the `Home()` method is called.  Assigning a function block which implements `I_MotionSequence` will automatically assign the axis' `AXIS_REF` for use in whatever function blocks you choose.  The instantiation of custom home routine function block should take place in the parent of the `FB_BasicAxis` instance.  **The default behavior is to set the current position as zero when this property is not set and the Home() method is called.** 

#### ResetMethod
````PROPERTY ResetMethod : I_MotionSequence````


You can optionally assign an external sequence of events to occur when the `Reset()` method is called.  This can be useful, for instance, when using an AX5000 or some drive that needs a separate reset routine to be called in addition to MC_Reset.  Assigning a function block which implements `I_MotionSequence` will automatically assign the axis' `AXIS_REF` for use in whatever function blocks you choose.  The instantiation of custom reset routine function block should take place in the parent of the `FB_BasicAxis` instance.  **The default behavior is to call MC_Reset when this property is not set and the Reset() method is called.** 

### Examples
**Enabling Axis**
````
MyAxis.CyclicLogic();

CASE State OF
  0:
    IF MyAxis.Enable() THEN
      State := State + 10;
    END_IF
  10:
    IF MyAxis.Enabled THEN
      State := State + 10;
    END_IF
  20:
    //Do things	
END_CASE
````

**Command a discrete move**
````
CASE State OF
  0:
    MyAxis.Velocity := 10;
    IF MyAxis.MoveAbsolute(100, FALSE) THEN
      State := State + 10;
    END_IF
		
  10:
    IF NOT MyAxis.Busy THEN
      State := State + 10;
    END_IF
		
  20:
    //More things
END_CASE
````

**Command a velocity move and then change velocity**
````
CASE State OF
  0:
    IF MyAxis.MoveVelocity(100, FALSE) THEN
      State := State + 10;
    END_IF
		
  10:
    IF ChangeVelocity THEN
      MyAxis.MoveVelocity(10, TRUE);
      State := State + 10;
    END_IF
		
  20:
    //More things
END_CASE
````

**Proper sequencing of multiple axes**
Resist the temptation to combine commands to multiple axes in the same state/line.  Depending on the command, you can find yourself in a race condition.

**Less typing, more headaches:**
````
CASE State OF
  0:
    //Move is issued to both axes--okay
    IF MyAxis.MoveRelative(10, FALSE) AND MyOtherAxis.MoveRelative(5, FALSE) THEN
      State := State + 10;
    END_IF
  10:
    //MyOtherAxis finishes its move first and second command is issued
    //MyAxis is still busy at this point, so command is ignored until first move is complete
    //Commands end up flip-flopping and axes goes nowhere near where you intended
    IF MyAxis.MoveRelative(1, FALSE) AND MyOtherAxis.MoveRelative(5, FALSE) THEN
      State := State + 10;
    END_IF

  20:
    //You may or may not ever get here...
    IF NOT MyAxis.Busy AND NOT MyOtherAxis.Busy THEN
     State := State + 10;
    END_IF
END_CASE
````
**Result**
![image](https://user-images.githubusercontent.com/18381949/198604985-1870ff9c-d68f-4554-8ea6-4ad52e49fcb3.png)

**More states, but axes go where you want them to:**
````
CASE State OF
  0:
    IF MyAxis.MoveRelative(10, FALSE) THEN
      State := State + 10;
    END_IF
  10:
    IF MyOtherAxis.MoveRelative(5, FALSE) THEN
      State := State + 10;
    END_IF
  20:
    //Wait for both axes to be done
    IF NOT MyAxis.Busy AND NOT MyOtherAxis.Busy THEN
      State := State + 10;
    END_IF
  30:
    IF MyAxis.MoveRelative(1, FALSE) THEN
      State := State + 10;
    END_IF
  40:
    IF MyOtherAxis.MoveRelative(5, FALSE) THEN
      State := State + 10;
    END_IF
  50:
    IF NOT MyAxis.Busy AND NOT MyOtherAxis.Busy THEN
      State := State + 10;
    END_IF
END_CASE
````
**Result**
![image](https://user-images.githubusercontent.com/18381949/198605047-022961fe-6d96-4b5c-8cca-97586fe20ea9.png)
## FB_BasicSlaveAxis
(extends `FB_BasiciAxis`, implements `I_BasicSlaveAxis`)

Complete implementation of I_BasicSlaveAxis.  For use as a PackML component, use `FB_Component_BasicSlaveAxis`.

### Notes
- See `FB_BasicAxis` for documentation of base motion funcntions

### Examples
**Couple two axes at 1:1 ratio**
````
CASE State OF
  0:
    MySlaveAxis.Master1 REF= MyMasterAxis.Axis;
    MySlaveAxis.RatioMaster1 := 1.0;
    IF MySlaveAxis.GearIn() THEN
      State := State + 10;
    END_IF
		
  10:
    IF MySlaveAxis.InGear THEN
      State := State + 10;
    END_IF
END_CASE

````

**Adjusting ratio on the fly**
````
CASE State OF
  0:
    MySlaveAxis.Master1 REF= MyMasterAxis.Axis;
    MySlaveAxis.RatioMaster1 := 1.0;
    IF MySlaveAxis.GearIn() THEN
      State := State + 10;
    END_IF

  10:
    IF MySlaveAxis.InGear THEN
      State := State + 10;
    END_IF
		
  20:
    IF MyMasterAxis.MoveVelocity(100, FALSE) THEN
      State := State + 10;
    END_IF

  30:
    IF AdjustRatio THEN
      MySlaveAxis.RatioMaster1 := 5.0;
      State := State + 10;
    END_IF	
END_CASE
````
**Result**
![image](https://user-images.githubusercontent.com/18381949/232135614-af403f1b-7ae5-4dd5-ad5d-adfa9dc4f8f6.png)




**Phase adjustments using multimaster gearing**
You can gear a second (and third/fourth) master to the same slave axis.  This can be useful when you need to make phase adjustments to a master/slave coupling (conveyor gapping, etc.)  Moves made to the additional masters are superimposed against the other masters according to the dynamics of the phase adjustment moves.
````
CASE State OF
  0:
    MySlaveAxis.Master1 REF= MyMasterAxis.Axis;
    MySlaveAxis.Master2 REF= MyPhaseAdjustAxis.Axis;
    MySlaveAxis.RatioMaster1 := 1.0;
    MySlaveAxis.RatioMaster2 := 1.0;
		
    IF MySlaveAxis.GearIn() THEN
      State := State + 10;
    END_IF
		
  10:
    IF MySlaveAxis.InGear THEN
      State := State + 10;
    END_IF
		
  20:
    //Start master axis
    IF MyMasterAxis.MoveVelocity(100, FALSE) THEN
      State := State + 10;
    END_IF
  30:
    IF AdjustPhase THEN
      //Advance phase of slave by +100 units
      IF MyPhaseAdjustAxis.MoveRelative(100, FALSE) THEN
        State := State + 10;
      END_IF
    END_IF
  40:
    IF NOT MyPhaseAdjustAxis.Busy THEN
      //Advance phase of slave by -200 units
      IF MyPhaseAdjustAxis.MoveRelative(-200, FALSE) THEN
        State := State + 10;
      END_IF			
    END_IF
END_CASE
````

**Result**
![image](https://user-images.githubusercontent.com/18381949/232135648-f9989cb8-3a61-45c9-aace-79ec48bffa55.png)



##FB_CamSlaveAxis
(extends `FB_BasicAxis`, implements `I_CamSlaveAxis`)

Complete implementation of I_CamSlaveAxis.  For use as a PackML component, use `FB_Component_CamSlaveAxis`.

###Notes
- See `FB_BasicAxis` for documentation of base motion functions
- `CamParameters.CamTable[]` holds cam definition data for 1 to `Parameters_NCCamAxis.CAM_SLAVE_AXIS_TABLES` cam tables
- Each instance of `ST_CamPoints` holds 1 to `1..Parameters_NCCamAxis.CAM_SLAVE_AXIS_MAX_CAM_POINTS` of `MC_MotionFunctionPoints` (see [Infosys](https://infosys.beckhoff.com/english.php?content=../content/1033/tcplclibmc2_camming/460448267.html&id=))
- Once a slave is coupled to its master, `CamParameters.TableSelect` specifies which `CamParameters.CamTable[]` is to be run.  The switch-out happens automatically and according to `CamParameters.ChangeOptions`.  **The default behavior is an instantaneous switch**
- Update `CamParameters.ChangeOptions` and use `ChangeMode()` to modify this behavior
- Table data of the currently running cam can be updated on the fly using `UpdateTable()` after updating `CamParameters.CamTable[]`.  Same online change behavior mentioned above applies.

###Examples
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
![image](https://user-images.githubusercontent.com/18381949/232135833-ff0628e4-4c0a-45a6-ab95-096d8c4db30c.png)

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
![image](https://user-images.githubusercontent.com/18381949/232135858-5b1c406e-c122-4be4-83bc-7e0a93f81e57.png)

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
![image](https://user-images.githubusercontent.com/18381949/232135884-2e98f450-055c-4830-8dc9-754881151b2e.png)
**Change To Different Table**
````
CamParameters.TableSelect := 2;
IF Slave.RunningTable = 2 THEN
	SequenceState := 0;
END_IF
````

**Result**
![image](https://user-images.githubusercontent.com/18381949/232135919-654071f3-e8a5-46ce-aded-8040f7c68d83.png)

**Pre-Couple Sync Behavior**
- `StartSync()` is called
- Correct slave position according to current master position is looked up using `MC_ReadCamTableSlaveDynamics`
- `MC_MoveModulo` is performed on Slave to bring into sync with master according to cam
- `MC_CamIn` is executed--slave is now coupled
![image](https://user-images.githubusercontent.com/18381949/232135941-e16b0246-b175-4222-b93f-6d2dfe54e9cd.png)

**Manually Positioning Slave Prior to Coupling**
It is possible that you might want to control the pre-couple synchronization move of the slave on your own.  Use `FindSyncPos()` or `FindSlavePos()` to do this.  After looking up the sync position and manually moving slave axis, use `StartCouple()` instead of `StartSync()`.

**FindSyncPos() Result**
![image](https://user-images.githubusercontent.com/18381949/232135961-5682f028-e5d5-40f3-9247-0a2feaa7143f.png)

**FindSlavePos() Use**
![image](https://user-images.githubusercontent.com/18381949/232135971-67a97cb9-eb8c-4e94-94d9-0d0e2e4845e9.png)






## FB_HomeRoutine_HardStop
````
FUNCTION_BLOCK FINAL FB_HomeRoutine_HardStop EXTENDS FB_CyclicFB IMPLEMENTS I_MotionSequence
````

Sets torque limit and moves axis at a set velocity toward specified end of travel.  When a mechanical interference is detected via increasing position lag, sets home to interference position.

### Properties
|**Property**|**Type**|**Access**|**Description**|
|--|--|--|--|
|HomePosition|LREAL|RW|Get/Set position that should be set once hard stop is detected|
|Parameters|ST_StepBlockLagBasedParameters|RW|Get/Set parameter structure|

## FB_HomeRoutine_SetPosition 
````
FUNCTION_BLOCK FINAL FB_HomeRoutine_SetPosition EXTENDS FB_CyclicFB IMPLEMENTS I_MotionSequence
````

Sets current axis position equal to `HomePosition` property.

### Properties
|**Property**|**Type**|**Access**|**Description**|
|--|--|--|--|
|HomePosition|LREAL|RW|Get/Set position that should be set|

## FB_HomeRoutine_SetZeroHere
````
FUNCTION_BLOCK FINAL FB_HomeRoutine_SetZeroHere EXTENDS FB_CyclicFB IMPLEMENTS I_MotionSequence
````

Sets current axis position to 0.0

# DUTs
## ST_StepBlockLagBasedParameters
````
TYPE ST_StepBlockLagBasedParameters :
    STRUCT
        Direction              : MC_Home_Direction := mcNegativeDirection;
        Velocity               : LREAL             := 10;
        Acceleration           : LREAL             := 100;
        Deceleration           : LREAL             := 100;
        Jerk                   : LREAL             := 1000;
        DetectionVelocityLimit : LREAL             := 5;
        DetectionVelocityTime  : TIME              := T#500MS;
        TimeLimit              : TIME;
        DistanceLimit          : LREAL;
        TorqueLimit            : LREAL            := 10;
        LagLimit               : LREAL            := 10;
        Options                : ST_Home_Options3 := (InstantLagReduction := TRUE);
    END_STRUCT
END_TYPE
````


|**Property**|**Type**|**Description**|
|--|--|--|
|Direction|LREAL|Enumeration that defines the initial direction of movement for the search procedure|
|Velocity|LREAL|Maximum travel velocity (>0).|
|Acceleration|LREAL|Acceleration (≥0). If the value is 0, the standard acceleration from the axis configuration in the System Manager is used.|
|Deceleration|LREAL|Deceleration (≥0). If the value is 0, the standard deceleration from the axis configuration in the System Manager is used.|
|Jerk|LREAL|Jerk (≥0). If the value is 0, the standard jerk from the axis configuration in the System Manager is used.|
|DetectionVelocityLimit|LREAL|Velocity that must be fallen below for the time DetectionVelocityTime in order to detect driving against the fixed stop|
|DetectionVelocityTime|LREAL|Time for detecting the velocity undershoot when driving against the fixed stop.|
|TimeLimit|LREAL|Exceeding this time leads to the search procedure being aborted.|
|DistanceLimit|LREAL|Exceeding this distance in relation to the start position leads to the search procedure being aborted.|
|TorqueLimit|LREAL|The motor torque is limited to this value, in relation to the weight counterbalance that is possibly parameterized in the drive, in order to avoid mechanical damage.|
|LagLimit|LREAL|Position lag value which, if exceeded, leads to detection of driving against the fixed stop|
|Options|ST_Home_Options3|InstantLagReduction: When referencing to a mechanical fixed stop, the sudden stop produces a position lag in the NC axis, which is dissipated with the parameterized dynamic values in the further course. This can lead to an assumed delay when observing the sequence, but it is purposeful in particular with "soft" fixed stops. The position lag is dissipated abruptly by setting this flag|






## FB_ResetRoutine_CoEDrive
````
FUNCTION_BLOCK FINAL FB_ResetRoutine_CoEDrive EXTENDS FB_BaseFB IMPLEMENTS I_MotionSequence
````

Issues a basic `MC_Reset` command against the assigned axis.  Default behavior for `FB_BasicAxis`, `FB_BasicSlaveAxis`.


## FB_ResetRoutine_SoEDrive
````
FB_ResetRoutine_SoEDrive EXTENDS FB_BaseFB IMPLEMENTS I_MotionSequence
````

Issues a SoE reset command, followed by `MC_Reset`.  For use with AX5000 drives.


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
**3.1.1**
- Fixed error in FB_Ringbuffer_xxx blocks where GetNewFB() always returned a pointer to MC_MoveAbsolute

**3.1.0**
- Migrated SPT_NC_Homing, SPT_NC_Drives, SPT_NC_Axis, SPT_NC_Basic_Slave, SPT_NC_CamSlave