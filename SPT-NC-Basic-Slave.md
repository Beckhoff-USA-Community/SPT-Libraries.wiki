- [Overview](#overview)
- [Class Diagram](#class-diagram)
- [Interfaces](#interfaces)
  * [I_BasicSlaveAxis](#i-basicslaveaxis)
    + [Properties](#properties)
    + [Methods](#methods)
- [Function Blocks](#function-blocks)
  * [FB_BasicSlaveAxis](#fb-basicslaveaxis)
    + [Notes](#notes)
    + [Examples](#examples)
- [Changelog](#changelog)

# Overview
NC axis wrapper function block including basic coupling features (Gearing).  This function block can be used without any PackML-related functions and does not by itself implement any of the component model interfaces.  Use `FB_Component_BasicSlaveAxis` for PackML-based projects.

Extends `FB_BasicAxis` and thus can be used in exactly the same way for non-gearing functions.

# Class Diagram
[![](https://mermaid.ink/img/pako:eNqlVFtvgjAU_ivNedoyJXITIcZEHC4kThb1YVlITAN1I9NiABed87-vgEAdzpitPEC_y_lO2tI9eKFPwABvieP4PsCvEV651KWIDXs-2HnLwBuaqNn86rG5iWMyNHN2aB6nSBA4MqVKwam_dNT5Y4liXnXADIHX3wZx0UJpSWPyp-qGl3Llz0iqnnPgR-J0iT8IH8sJ-Vq8rneS8JuODy7RIj3bhRq7z8l0dLs2TUi0wB7p9Sr4znScEbLpA8ERh06soTWxxgMLzRzUf7anc4agRxyzEuKVOulKnXylTuF0o4nVH6EJToKw3lSNlC6R8iWSy8wWKl0mm97cnoGdTVLgh-p0nexLbUumTzM0HqAULzblvJcd_ZoxhdFstya8l_cVh_g6J-8t_7c_Wf-bWy7UyYq4FBqwItEKBz67drLiLiRvZEVcMNinj6N3F1x6YDq8ScLpjnpgJNGGNGCz9nFCjrcUGAu8jBm6xhSMPWzBUDRBFWW13WrJuiqJit6AHRiipAuy1hYVTZckUdPahwZ8hiEr0BI6oqZ2Uq6l6orSkbJqLxmZRxI_SMLo8XhJpq_DNwRmh7s)](https://mermaid.live/edit#pako:eNqlVFtvgjAU_ivNedoyJXITIcZEHC4kThb1YVlITAN1I9NiABed87-vgEAdzpitPEC_y_lO2tI9eKFPwABvieP4PsCvEV651KWIDXs-2HnLwBuaqNn86rG5iWMyNHN2aB6nSBA4MqVKwam_dNT5Y4liXnXADIHX3wZx0UJpSWPyp-qGl3Llz0iqnnPgR-J0iT8IH8sJ-Vq8rneS8JuODy7RIj3bhRq7z8l0dLs2TUi0wB7p9Sr4znScEbLpA8ERh06soTWxxgMLzRzUf7anc4agRxyzEuKVOulKnXylTuF0o4nVH6EJToKw3lSNlC6R8iWSy8wWKl0mm97cnoGdTVLgh-p0nexLbUumTzM0HqAULzblvJcd_ZoxhdFstya8l_cVh_g6J-8t_7c_Wf-bWy7UyYq4FBqwItEKBz67drLiLiRvZEVcMNinj6N3F1x6YDq8ScLpjnpgJNGGNGCz9nFCjrcUGAu8jBm6xhSMPWzBUDRBFWW13WrJuiqJit6AHRiipAuy1hYVTZckUdPahwZ8hiEr0BI6oqZ2Uq6l6orSkbJqLxmZRxI_SMLo8XhJpq_DNwRmh7s)

---
# Interfaces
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


---
# Function Blocks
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
![image.png](/.attachments/image-9158b4d0-e15f-4eda-8322-f6cf02b86187.png)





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
![image.png](/.attachments/image-f671647a-1396-4cdf-b854-0fd88d6fb1af.png)



# Changelog
**3.0.4**
- Fixed Reset() was not making SUPER^.Reset() call and was leaving errors hanging

**3.0.3**
- Added logic to support cyclical call to FBs assigned to HomeMethod and ResetMethod--previously these FBs needed to be called cyclically outside of the axis instance

**3.0.2**
- Changed reset interlock logic to allow Reset() to be called while coupled in order to reset flags.  Coupled axes need to be reset via reset of the master.

**3.0.1**
- Removed ratio >= 0 validation.  Setting ratio to zero will cause slave to stop without decoupling.

**3.0.0**
- Initial release