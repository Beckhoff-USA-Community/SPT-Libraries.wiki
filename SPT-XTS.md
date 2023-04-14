  * [Overview](#overview)
  * [Mover Exchange](#mover-exchange)
  * [Class Diagram](#class-diagram)
  * [Interfaces](#interfaces)
    + [I_XTS_ApplicationStation](#i-xts-applicationstation)
      - [Properties](#properties)
    + [I_XTS_Xpu](#i-xts-xpu)
      - [Properties](#properties-1)
      - [Methods](#methods)
    + [I_XTS_InfoStation](#i-xts-infostation)
      - [Properties](#properties-2)
      - [Methods](#methods-1)
    + [I_XTS_Mover](#i-xts-mover)
      - [Properties](#properties-3)
        * [Dynamics](#dynamics)
        * [Feedback](#feedback)
        * [Status](#status)
      - [Methods](#methods-2)
    + [I_XTS_Part](#i-xts-part)
      - [Properties](#properties-4)
    + [I_XTS_StationNeighbor](#i-xts-stationneighbor)
      - [Properties](#properties-5)
      - [Methods](#methods-3)
    + [I_XTS_Track](#i-xts-track)
      - [Properties](#properties-6)
      - [Methods](#methods-4)
- [Changelog](#changelog)


## Overview

The XPU component serves as a wrapper to functions and classes provided by the `Tc3_XTS_Utility` library.

The intention for the component is to insulate the application programmer from the 'messy middle' of buffering movers, handling relationships between stations, group motion setup and maintenance, etc.

Consider an assembly machine utilizing XTS as a product transport mechanism.  An assembly machine typically consists of multiple stations each performing a discrete operation on a part which is moved serially though the machine.  Ideally a team of developers should be able to work on such a machine simultaneously, concerning themselves only with the logic and operations specific to a particular station.  The passing of an XTS mover to and from a station should be secondary to the developer's efforts.  Additionally, the locations of the stations on the machine base should be flexible and otherwise transparent to the developer.

The existing XTS configuration tools continue to be utilized.  Station position(s) and number of movers required are parameterized in the XTS Configuration Tool via the Stations section.  The XPU component will collect all of the configured parameters via the `Tc3_XTS_Utility` library.

At the application layer, a station need only implement a relatively lightweight interface `I_XTS_ApplicationStation` and make itself known to the XPU component.  During initialization, the XPU component will establish the necessary links and assign an instance of `I_XTS_InfoStation` to the station.  `I_XTS_InfoStation ` is the interface through which a station can request mover(s) from the XPU component.

## Mover Exchange
The function blocks linked to the NC axes corresponding to XTS movers are contained within `FB_Component_XPU`.  They are each associated via interface pointer with only one `InfoStation` at a time.  The XPU component maintains a list of stations and their associated "neighbors"--one upstream and another downstream.  `ApplicationStations` and their specific logic dictates when they are done with/need another mover.  They request a mover from their associated `InfoStation`, which passes this request to the XPU for processing.

The movement of a mover's interface pointer from one InfoStation's buffer to another takes place in a single PLC scan.

An illustration of this exchange:
[![](https://mermaid.ink/img/pako:eNqNVctu2zAQ_JUtL73IRvyI7AhFggAuCqHoA1AFOIUvjLSWCFukSlJx3SD_nqUkv2K5iC8muMvZ2dkh9cwSlSILmME_FcoEZ4JnmhcLCfQrubYiESWXFmYRcAMztZHGauQF3JflWiTcCiUjW_91HArfHArlUl3Mnrvk-c_4PBLXOHH5HpQ4Osntotkc-q4sgnpCTb15szC40By0x4DLFD496tvudmAl1Qb4o6osIE9yUDZHvatF6vVub8FV-YIWOEjcQOGK7zNCSphTWDwhFEgpbfgN1dCjpOO6JTcGDbEDIS3qJU8QrAJhDa6XNWGnB4W5zqoCSSGK7lU-IBMs7ULBbZITHrE_BayRCJWoiyx_VC21OdGOw5b3BWku9DL33EFXtO3hpN7_XHPAiKMaZD_u42HtNx31d4zKIcc0hjgK4F4jbFUFqZIIG2FzEkQ4VYTM7trUqNerW39AnkOmgOfI07py5sQQNOcN3-5xSSg3_xAoTac1-oYMi-lOn7uz5kKvtkyX8Ts1c-NZCm1sA0hBoGtd4c5iZEKy4qE7U7ULR-S8w4N3e413H7D8cO7IAD7LukzjmqNZu4rO906lXzmXKwPhx_UaLF85fc77pUuI3VBxC-Xcb4GIusn0Ww82oROpMv7UtMa7CDkRfnwFcnqycln6WKfjhyGACGVqDvfVyaxKlGB2c1BGuAXzWIG64CKl5_TZIS0Y9VDgggW0THHJq7VdsIV8oVReWRVtZcICqyv0WFWm3O5eXxYs-drQLj1oLHhmf1kw9PtTf-CPJ5Or0WA0Hvse27JgdNUfXk_964E_HQ8n45vr4YvH_ilFCFf9ydAf-Tf-ZHozGQ8opYb7XQebmpgKq_S35gNQfwdeXgHeZP3S?type=png)](https://mermaid.live/edit#pako:eNqNVctu2zAQ_JUtL73IRvyI7AhFggAuCqHoA1AFOIUvjLSWCFukSlJx3SD_nqUkv2K5iC8muMvZ2dkh9cwSlSILmME_FcoEZ4JnmhcLCfQrubYiESWXFmYRcAMztZHGauQF3JflWiTcCiUjW_91HArfHArlUl3Mnrvk-c_4PBLXOHH5HpQ4Osntotkc-q4sgnpCTb15szC40By0x4DLFD496tvudmAl1Qb4o6osIE9yUDZHvatF6vVub8FV-YIWOEjcQOGK7zNCSphTWDwhFEgpbfgN1dCjpOO6JTcGDbEDIS3qJU8QrAJhDa6XNWGnB4W5zqoCSSGK7lU-IBMs7ULBbZITHrE_BayRCJWoiyx_VC21OdGOw5b3BWku9DL33EFXtO3hpN7_XHPAiKMaZD_u42HtNx31d4zKIcc0hjgK4F4jbFUFqZIIG2FzEkQ4VYTM7trUqNerW39AnkOmgOfI07py5sQQNOcN3-5xSSg3_xAoTac1-oYMi-lOn7uz5kKvtkyX8Ts1c-NZCm1sA0hBoGtd4c5iZEKy4qE7U7ULR-S8w4N3e413H7D8cO7IAD7LukzjmqNZu4rO906lXzmXKwPhx_UaLF85fc77pUuI3VBxC-Xcb4GIusn0Ww82oROpMv7UtMa7CDkRfnwFcnqycln6WKfjhyGACGVqDvfVyaxKlGB2c1BGuAXzWIG64CKl5_TZIS0Y9VDgggW0THHJq7VdsIV8oVReWRVtZcICqyv0WFWm3O5eXxYs-drQLj1oLHhmf1kw9PtTf-CPJ5Or0WA0Hvse27JgdNUfXk_964E_HQ8n45vr4YvH_ilFCFf9ydAf-Tf-ZHozGQ8opYb7XQebmpgKq_S35gNQfwdeXgHeZP3S)



## Class Diagram
**For illustration only**

[![](https://mermaid.ink/img/pako:eNqlVF1vmzAU_SvIT9uUooQQSFBVKUu1ag-pMiWVqo2psuAmsxpsZJuqWZT_PttAMKHhZSABOvf43I9jfEQJSwFFKNljIe4J3nGcxVTfjroeF87NzRdnMX_grMhb2PydiJqmvw24Zlt5z8kb1JFnKVacJSAEobsnSqSiOUv2BlxHezgrzGVPeMNx8lrWWacyz29fXxYsyxkFKl-eV0-aO8_zPUmwJIyupXlpqrWoeuqUmt8RKcMmZU-87Op6vBpiD-M73bKqwh6WmochAq_yWcu6Oq57pf-668q7svwSOrto4Spit6lkG4fOUOVKCzvvncYps9c63R3LYO2E-PW7AYxwCzH6LcTq-oyfLpN2Z3H8UOEi0Y8CCrAkG0FrjaV0beQfCZqJS5avmCCt4vX1ANLwP322MOVMB9zg1zZ4UWfnL7Kqvb3dJMqKu7v_cKCbztqk_bmuGtfIPS5aEuuDkJA5S0zxDnitdUIDlAHPMEnVgWYWxEj-gQxiFKnPFLa42MsYxVRTcSHZ-kATFElewAAVeYolVEcgirZ4LxSaY4qiI3pHkRe402AU-GE4HI_Gvh8M0AFF46HrTabBZBRMfS_0ZxPvNEB_GVMKQzf0gnEwC8LpLPRHimLkfppgmRNSIhlfVkewfp3-Ab2GtfA?type=png)](https://mermaid.live/edit#pako:eNqlVF1vmzAU_SvIT9uUooQQSFBVKUu1ag-pMiWVqo2psuAmsxpsZJuqWZT_PttAMKHhZSABOvf43I9jfEQJSwFFKNljIe4J3nGcxVTfjroeF87NzRdnMX_grMhb2PydiJqmvw24Zlt5z8kb1JFnKVacJSAEobsnSqSiOUv2BlxHezgrzGVPeMNx8lrWWacyz29fXxYsyxkFKl-eV0-aO8_zPUmwJIyupXlpqrWoeuqUmt8RKcMmZU-87Op6vBpiD-M73bKqwh6WmochAq_yWcu6Oq57pf-668q7svwSOrto4Spit6lkG4fOUOVKCzvvncYps9c63R3LYO2E-PW7AYxwCzH6LcTq-oyfLpN2Z3H8UOEi0Y8CCrAkG0FrjaV0beQfCZqJS5avmCCt4vX1ANLwP322MOVMB9zg1zZ4UWfnL7Kqvb3dJMqKu7v_cKCbztqk_bmuGtfIPS5aEuuDkJA5S0zxDnitdUIDlAHPMEnVgWYWxEj-gQxiFKnPFLa42MsYxVRTcSHZ-kATFElewAAVeYolVEcgirZ4LxSaY4qiI3pHkRe402AU-GE4HI_Gvh8M0AFF46HrTabBZBRMfS_0ZxPvNEB_GVMKQzf0gnEwC8LpLPRHimLkfppgmRNSIhlfVkewfp3-Ab2GtfA)

## Interfaces
### I_XTS_ApplicationStation
**Application Stations** are the function blocks that hold the actual logic of a machine station.  They are responsible for positioning movers and performing any other operations on the part(s) being conveyed.

Application Stations are linked 1:1 via interface pointer to their respective InfoStations.  In other words, an Application Station can only have one linked InfoStation and vice-versa.  This link is bi-directional.

InfoStations take care of the intricacies of buffer management, station relationships, etc. and actually contain the buffer of movers within them.  Application Stations work alongside InfoStations at the application layer to signal when their particular logic and sequence can either accommodate a new mover or is finished with a mover under its control.

#### Properties
|**Property**|**Type**|**Access**|**Description**|
|--|--|--|--|
|CanAcceptMover|BOOL|RO|Get whether or not this station can accept an additional mover into its buffer|
|CanReleaseMover|BOOL|RO|Get whether or not this station can release a mover from its buffer|
|Config|ST_StationConfig|RW|Get/Set configuration struction for this station
|InfoStation|I_XTS_InfoStation|WO|Set the InfoStation that is associated with this station|
|Name|STRING|RO|Get the friendly name of this station|
|TrackOID|OTCID|Get the OID of the Track that this station is associated with

### I_XTS_Xpu	
#### Properties
|**Property**|**Type**|**Access**|**Description**|
|--|--|--|--|
|InSimulationMode|BOOL|RO|Returns `TRUE` if the XPU driver is set to run in simulation mode

#### Methods
|**Method**|**Return Type**|**Access**|**Description**|
|--|--|--|--|
|GetPositionOnTrack|LREAL|PUBLIC|Given a position on a particular part, along with the `OTCID` of part & track, returns the corresponding track position|
|GiveMover|BOOL|PUBLIC|Returns `TRUE` when a mover has been added to the `MoverQueue` of the requesting station|

### I_XTS_InfoStation
An InfoStation is a zone which spans a part, as defined by a Start and End position along the part.  Note that the XTS configuration tool allows for the specification of multiple parts in an InfoStation definition.  **This is not supported by this component/framework.  An InfoStation can only be defined across a single part**.

Additionally, stop positions can be defined relative to the Start position.

#### Properties
|**Property**|**Type**|**Access**|**Description**|
|--|--|--|--|
|ApplicationStation|I_XTS_ApplicationStation|RW|Get/Set interface pointer to the function block who is controlling the application logic for this InfoStation
|Color|E_Colors_ARGB|RW|Get/Set the color of this InfoStation that will be displayed on the XTS Viewer
|MoverQueue|REFERENCE TO FB_MoverQueue|RO|Get a reference to the buffer of movers currently under this station's control
|NumberOfStops|UDINT|RO|Get the number of stop positions defined for this station
|StopPositions|REFERENCE TO ARRAY[1..TcIoXtsEnvironmentParameterList.MaxXtsStopPositionsPerStation] OF LREAL|RO|Get a reference to the stop positions defined for this station

#### Methods
|**Method**|**Return Type**|**Access**|**Description**|
|--|--|--|--|
|GetMover|BOOL|PUBLIC|Returns `TRUE` when a mover has been successfully passed from the upstream neighbor station and is ready to be commanded by this station
|GetPositionOnTrack|LREAL|PUBLIC|Given a position on a relative to the **start position** of this station, along with the `OTCID` of the desired **track**, returns the corresponding **track** position


### I_XTS_Mover
(extends `I_CyclicFB`)

Defines basic required functionality for an XTS mover.

#### Properties
|**Property**|**Type**|**Access**|**Description**|
|--|--|--|--|
|Axis|REFERENCE TO AXIS_REF|RO|Returns an AXIS_REF for use in external motion functions, etc.|
|LimitBipolarCurrent|BOOL|RW|Enable/Disable the limiting of current to the mover|
|MoverID|UDINT|RO|Returns the mover index on its associated XTS|
|Override|LREAL|RW|Get/Set axis override (100.0 = 100%)|
|State|E_MoverState|RO|Returns the current state of the mover|
|Station|I_Station|RW|Get/Set the station to which this mover has been assigned|

##### Dynamics
|**Property**|**Type**|**Access**|**Description**|
|--|--|--|--|
|Acceleration|LREAL|RW|Get/Set acceleration input to motion functions|
|Deceleration|LREAL|RW|Get/Set deceleration input to motion functions|
|Jerk|LREAL|RW|Get/Set jerk input to motion functions|
|Velocity|LREAL|RW|Get/Set velocity input to motion functions (exception: `MoveVelocity()`)|

##### Feedback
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

##### Status
|**Property**|**Type**|**Access**|**Description**|
|--|--|--|--|
|Enabled|BOOL|RO|Axis is enabled|
|InPosition|BOOL|RO|Axis is within target position window|
|Stopped|LREAL|BOOL|Axis is not moving|


#### Methods
|**Method**|**Return Type**|**Access**|**Description**|
|--|--|--|--|
|Disable|BOOL|PUBLIC|Disable axis|
|Enable|BOOL|PUBLIC|Enable axis|
|JoinGroup|BOOL|PUBLIC|Join the associated collision avoidance group|
|LeaveGroup|BOOL|PUBLIC|Leave the associated collision avoidance group|
|MoveAbsoluteCA|BOOL|PUBLIC|Initiate an absolute move with collision avoidance|
|MoveRelativeCA|BOOL|PUBLIC|Initiate a relative move with collision avoidance|
|Reset|BOOL|PUBLIC|Reset axis|
|Stop|BOOL|PUBLIC|Commands a stop of the mover|

### I_XTS_Part
A part is a collection of XTS motor modules, typically segmented by infeed modules.  An XTS system is comprised of one or many parts.

#### Properties
|**Property**|**Type**|**Access**|**Description**|
|--|--|--|--|
|Name|STRING|RO|Returns the object name of the associated XPU part
|ReadyToEnable|BOOL|RO|Returns `TRUE` if the `DriveState` of the part is satisfactory for enabling movers


### I_XTS_StationNeighbor
**Internal** type used to keep track of upstream/downstream relationships between InfoStations.  This should not be used at the application level and is only documented here for clarity.

#### Properties
|**Property**|**Type**|**Access**|**Description**|
|--|--|--|--|
|StationName|STRING|RO|Returns friendly name of the associated Application Station

#### Methods
|**Method**|**Return Type**|**Access**|**Description**|
|--|--|--|--|
|GiveMover|BOOL|PUBLIC|Returns `TRUE` when an InfoStation has successfully passed a mover to its downstream neighbor
|TakeMover|BOOL|PUBLIC|Returns `TRUE` when an InfoStation accepts a mover into its buffer


### I_XTS_Track
A track is a logical path that XTS movers exist on.  Tracks are defined by including one or many parts.  The datum point of a track is typically the upstream side of the first part.  Multiple tracks can exist in the same XTS system, and can also overlap.  This means that a the same physical position on an XTS system can be a different track position, depending on how the track is defined.  A mover can only be assigned to one track at a time.  Collision avoidance is performed according to track.  This means that given a lineup of stationary movers, all avoiding collision, if a mover is assigned to a different track the movers upstream of that one will advance and collide.

#### Properties
|**Property**|**Type**|**Access**|**Description**|
|--|--|--|--|
|IsClosed|BOOL|RO|Returns `TRUE` if the track is a closed loop
|Length|LREAL|RO|Returns the length of the part in millimeters
|Name|STRING|RO|Returns the object name of the track

#### Methods
|**Method**|**Return Type**|**Access**|**Description**|
|--|--|--|--|
|GetTrackPositionByPart|LREAL|PUBLIC|Given a position on a particular part, along with the `OTCID` of the part, returns the corresponding track position|


---
# Changelog
**3.1.0**
- Initial release