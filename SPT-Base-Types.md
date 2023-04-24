- [Class Diagram](#class-diagram)
- [Interfaces](#interfaces)
  * [I_BaseFB](#i-basefb)
  * [I_CyclicFB](#i-cyclicfb)
  * [I_ComponentBase](#i-componentbase)
    + [Properties](#properties)
      - [ParentResponseDefinitions](#parentresponsedefinitions)
    + [Methods](#methods)
  * [I_PackML_Control](#i-packml-control)
    + [Properties](#properties-1)
    + [Methods](#methods-1)
  * [I_PackML_BaseModule](#i-packml-basemodule)
    + [Properties](#properties-2)
  * [I_PackML_ExternalController](#i-packml-externalcontroller)
    + [Properties](#properties-3)
    + [Methods](#methods-2)
- [Function Blocks](#function-blocks)
  * [FB_BaseFB](#fb-basefb)
    + [Methods](#methods-3)
      - [Trace()](#trace--)
      - [TraceWithJson()](#tracewithjson--)
  * [FB_CyclicFB](#fb-cyclicfb)
  * [FB_ComponentBase](#fb-componentbase)
    + [Methods](#methods-4)
      - [CreateEvents()](#createevents--)
      - [HMICommunication()](#hmicommunication--)
      - [Initialize()](#initialize--)
      - [Monitoring()](#monitoring--)
      - [RaiseAlarm()](#raisealarm--)
      - [RaiseAlarmWithStrings()](#raisealarmwithstrings--)
      - [RaiseEventWithStrings()](#raiseeventwithstrings--)
  * [FB_PackML_BaseModule](#fb-packml-basemodule)
    + [Methods](#methods-5)
      - [General](#general)
      - [Alarm Handling](#alarm-handling)
      - [HMI](#hmi)
      - [Monitoring](#monitoring)
      - [Primary & Acting States](#primary---acting-states)
  * [FB_TraceLog](#fb-tracelog)
    + [Methods](#methods-6)
      - [AddEntry()](#addentry--)
      - [AddEntryWithJson()](#addentrywithjson--)
- [Parameters](#parameters)
  * [Parameters_Tracing](#parameters-tracing)
- [Design Notes](#design-notes)
- [Changelog](#changelog)

# Class Diagram
[![](https://mermaid.ink/img/pako:eNqNUl1rgzAU_StynzamovWzUgqzXcHRrQ_rGAxhZDFtZWpKjDDX-t-XarWu62D3Jck5556ThLsDTCMCHuAE5fk0RmuG0jCTRAVvPsrJzJdGe0URp0mJkxjP_Iad-S2tqvvxSSyqE7QdkqIISdfxmz9anBIaSX2nznrXgIcajYKME7ZCmIzHJ_jGXyzmkl_k5Tl2xxhlPfB5GjwuGzSYNnh1ntre5r-5QRbzCU23CeGkxzU2c7qO8dX1xajuY34k3b7nnCHM-0FLAZDWpQNeYr65z2nWJx4Q-yDs78CLjzuPrNtAhpSwFMWRmJJaHgLfkJSE4IltRFaoSHgIYVYJKSo4fSozDB5nBZGh2EaIk-NcteAWZeDt4BO8ga6pQ8PWrYFluKajuZYMJXiKramG7eiWaQxtTbctu5Lhi1LhcNC7jumYmq1plmsNzdrvtSYbexLFnLKH41wfluobMZjWRg?type=png)](https://mermaid.live/edit#pako:eNqNUl1rgzAU_StynzamovWzUgqzXcHRrQ_rGAxhZDFtZWpKjDDX-t-XarWu62D3Jck5556ThLsDTCMCHuAE5fk0RmuG0jCTRAVvPsrJzJdGe0URp0mJkxjP_Iad-S2tqvvxSSyqE7QdkqIISdfxmz9anBIaSX2nznrXgIcajYKME7ZCmIzHJ_jGXyzmkl_k5Tl2xxhlPfB5GjwuGzSYNnh1ntre5r-5QRbzCU23CeGkxzU2c7qO8dX1xajuY34k3b7nnCHM-0FLAZDWpQNeYr65z2nWJx4Q-yDs78CLjzuPrNtAhpSwFMWRmJJaHgLfkJSE4IltRFaoSHgIYVYJKSo4fSozDB5nBZGh2EaIk-NcteAWZeDt4BO8ga6pQ8PWrYFluKajuZYMJXiKramG7eiWaQxtTbctu5Lhi1LhcNC7jumYmq1plmsNzdrvtSYbexLFnLKH41wfluobMZjWRg)

---
# Interfaces
## I_BaseFB
Defines the most basic functionality of any function block used within the framework

|**Property**|**Type**|**Access**|**Description**|
|--|--|--|--|
|Busy|BOOL|RO|Function block is performing some action|
|Error|BOOL|RO|Function block has encountered an error condition|
|ErrorID|UDINT|RO|Error-specific identifier|


## I_CyclicFB 
(Extends I_BaseFB)

Adds to `I_BaseFB` the concept of initialization, as well as a unified entry point for cyclical code to be called.  You may have collections of `I_CyclicFB` which are iterated through, calling `CyclicLogic()` on each (see [SPT PackML Base](/SPT-Application-Framework/Framework-Libraries/SPT-PackML-Base)).
|**Property**|**Type**|**Access**|**Description**|
|--|--|--|--|
|InitComplete|BOOL|RO|Flag indicating that the function block is ready to use|

|**Method**|**Return Type**|**Access**|**Description**|
|--|--|--|--|
|CyclicLogic|null|PUBLIC|Entry point for code execution|

## I_ComponentBase
(extends `I_CyclicFB`)

Defines basic required functionality for component-level function blocks

### Properties
|**Property**|**Type**|**Access**|**Description**|
|--|--|--|--|
|CurrentAlarmSeverity|TcEventSeverity|RO|Highest severity of any currently active event(s)|
|InSimulation|BOOL|RW|Flag to indicate to component/parent that this component is running simulation code (defined per component)|
|Name|STRING|RW|Name of this component|
|ParentResponseDefinitions|ARRAY[0..4] OF E_AlarmResponse|RW|Defines how the parent of this component should react to each event severity|

#### ParentResponseDefinitions
````PROPERTY ParentResponseDefinitions : ARRAY[0..4] OF E_AlarmResponse````

The expected response type of a component's parent can be specified.  The actual response logic should be handled by the component's parent.  The parent can observe `CurrentAlarmSeverity` and then decide what to do in response.

**Example**
````
ParentResponseDefinitions[TcEventSeverity.Verbose]  := E_AlarmResponse.NoResponse;
ParentResponseDefinitions[TcEventSeverity.Info]     := E_AlarmResponse.NoResponse;
ParentResponseDefinitions[TcEventSeverity.Warning]  := E_AlarmResponse.Suspend_Immediate;
ParentResponseDefinitions[TcEventSeverity.Error]    := E_AlarmResponse.Abort_ImmediateError;
ParentResponseDefinitions[TcEventSeverity.Critical] := E_AlarmResponse.Abort_ImmediateError;
````

### Methods
|**Method**|**Return Type**|**Access**|**Description**|
|--|--|--|--|
|AllowHMIControl|null|PUBLIC|Signal to this component that external functions via HMI should be allowed|
|BlockHMIControl|null|PUBLIC|Signal to this component that external functions via HMI should be blocked|
|Reset|BOOL|PUBLIC|Command this component to execute its fault reset routine|

## I_PackML_Control

Defines basic control and feedback mechanisms for control of PackML modules

### Properties
|**Property**|**Type**|**Access**|**Description**|
|--|--|--|--|
|CurrentMode|E_PMLUnitMode|RO|Current PackML mode|
|CurrentState|E_PMLState|RO|Current PackML state|
|ModeCommand|DINT|RW|Commanded PackML mode|
|StateCommand|E_PMLCommand|RW|Commanded PackML state|

**Notes**
- You can request a mode/state change using the method call `ChangeState()` `ChangeMode()` or by setting the `StateCommand` `ModeCommand` properties--they both do the same thing

### Methods
|**Method**|**Return Type**|**Access**|**Description**|
|--|--|--|--|
|ChangeMode|null|PUBLIC|Request to enter a given mode|
|ChangeState|null|PUBLIC|Issue a specific PackML state command|

## I_PackML_BaseModule
(extends `I_CyclicFB`, `I_PackML_Control`)

Defines basic state & mode controls & status information required of all PackML modules (Machine Modules & Equipment Modules)

### Properties
|**Property**|**Type**|**Access**|**Description**|
|--|--|--|--|
|CurrentAlarmSeverity|TcEventSeverity|RO|Highest severity of any currently active event(s)|
|LogModeChanges|BOOL|RW|Enable/Disable logging of mode changes|
|LogStateChanges|BOOL|RW|Enable/Disable logging of PackML state changes|
|Name|STRING|RW|Name of this module|
|ParentResponseDefinitions|ARRAY[0..4] OF E_AlarmResponse|RW|Defines how the parent of this component should react to each event severity|


**ParentResponseDefinitions**
````PROPERTY ParentResponseDefinitions : ARRAY[0..4] OF E_AlarmResponse````

The expected response type of a component's parent can be specified.  The actual response logic should be handled by the component's parent.  The parent can observe `CurrentAlarmSeverity` and then decide what to do in response.

**Example**
````
ParentResponseDefinitions[TcEventSeverity.Verbose]  := E_AlarmResponse.NoResponse;
ParentResponseDefinitions[TcEventSeverity.Info]     := E_AlarmResponse.NoResponse;
ParentResponseDefinitions[TcEventSeverity.Warning]  := E_AlarmResponse.Suspend_Immediate;
ParentResponseDefinitions[TcEventSeverity.Error]    := E_AlarmResponse.Abort_ImmediateError;
ParentResponseDefinitions[TcEventSeverity.Critical] := E_AlarmResponse.Abort_ImmediateError;
````

## I_PackML_ExternalController
(extends `I_CyclicFB`, `I_PackML_Control`)

Defines complete means of external control of a PackML module

### Properties
|**Property**|**Type**|**Access**|**Description**|
|--|--|--|--|
|Control|I_PackML_Control|WO|Pointer to control interface of module (see [Register](|

### Methods
|**Method**|**Return Type**|**Access**|**Description**|
|--|--|--|--|
|ModeChanged|null|PUBLIC|Serves as a callback notification to external controllers that the module's mode has changed|
|StateChanged|null|PUBLIC|Serves as a callback notification to external controllers that the module's state has changed|

**Notes**
See `FB_PackML_BaseModule.RegisterExternalController()` for more information.

---
# Function Blocks
## FB_BaseFB
(abstract, implements `I_BaseFB`)

Contains property backers for all `I_BaseFB` properties.  This is the most basic building block of all framework function blocks.  Can be directly inherited--if so, entry point is up to the developer.

### Methods
|**Method**|**Return Type**|**Access**|**Description**|
|--|--|--|--|
|Trace|null|PUBLIC|Adds a message to the global trace log (see [SPT Tracing](/SPT-Application-Framework/Framework-Libraries/SPT-Tracing))|
|TraceWithJson|null|PUBLIC|Adds a message to the global trace log along with additional JSON object (see [SPT Tracing](/SPT-Application-Framework/Framework-Libraries/SPT-Tracing))|
|Marker|null|PUBLIC|Adds a message to the global trace log and sets its `Flags` to 1 (see [SPT Tracing](/SPT-Application-Framework/Framework-Libraries/SPT-Tracing))|

#### Trace()
````
METHOD PUBLIC Trace
VAR_INPUT
	Message : T_MaxString;
END_VAR
````

`Message` should be the textual description of the debug message

#### TraceWithJson()
````
METHOD PUBLIC TraceWithJson
VAR_INPUT
    Message : T_MaxString;
    Json    : T_MaxString;
END_VAR
````

`Message` should be the textual description of the debug message.  `Json` should be a properly formatted JSON object.
## FB_CyclicFB
(abstract, extends `FB_BaseFB`, implements `I_CyclicFB`)

Contains property backers for all `I_CyclicFB` properties.  `CyclicLogic()` is introduced as the entry point--**no code should be written in the body of function blocks extending** `FB_CyclicFB`  

## FB_ComponentBase
(abstract, extends `FB_CyclicFB`, implements `I_ComponentBase`)

Contains property backers for all `I_ComponentBase` properties as well as basic housekeeping code for all component-level function blocks.

All `PROTECTED` methods can and usually should be overridden for component-specific functionality (HMI commands, event handling, etc.) and then called using `SUPER^.Method()`.

### Methods
|**Method**|**Return Type**|**Access**|**Description**|
|--|--|--|--|
|CreateEvents|null|PROTECTED|Initializes base component events|
|HMICommunication|null|PROTECTED|Handles HMI command requests|
|Initialize|BOOL|PROTECTED|Basic initialization routine|
|Monitoring|null|PROTECTED|Monitors component functions and fires events as required|
|RaiseAlarm|null|PROTECTED|Raises an event with no arguments|
|RaiseAlarmWithStrings|null|PROTECTED|Raises an event and also accepts string arguments for contextual information|

#### CreateEvents()
````METHOD PROTECTED CreateEvents````

If a component has its own specific events defined, override this method to initialize them and then call `SUPER^.CreateEvents()` to initialize the base component events.

#### HMICommunication()
````METHOD PROTECTED HMICommunication````

Override and `SUPER^` call this method to implement component-specific HMI commands, status, configuration items.  The base method uses a predefined local `HMICommandActive_Descendant` as an interlock to ensure only one command is fired at a time, whether it's a base command or a component-specific command.  The base method also provides `HMICommandActive_Base` for you to use in your custom method extensions.

**Example**
````
SUPER^.HMICommunication();
HMICommand_MyComponent_RT(CLK := (ComponentBase_HMI.Status.HMIControlAvailable AND NOT HMICommandActive_Base) AND (MyComponent_HMI.Command.MyCommand XOR MyComponent_HMI.Command.MyOtherCommand));

//Signal to FB_ComponentBase that a command is active
HMICommandActive_Descendant := ComponentBase_HMI.Status.HMIControlAvailable AND (MyComponent_HMI.Command.MyCommand OR MyComponent_HMI.Command.MyOtherCommand OR MyComponent_HMI.Command.Jog);

//Process Momentary HMI requests
IF HMICommand_MyComponent_RT.Q THEN
    IF MyComponent_HMI.Command.MyCommand THEN
        MyCommand();
    ELSIF MyComponent_HMI.Command.MyOtherCommand THEN
        MyOtherCommand();
    END_IF
END_IF

//Handle non-momentary commands such as jogging
IF ComponentBase_HMI.Status.HMIControlAvailable AND NOT HMICommand_MyComponent_RT.Q THEN
    IF MyComponent_HMI.Command.Jog THEN
        MyComponent.Jog();
    END_IF
END_IF

//Update HMI status info
MyComponent_HMI.Status.Red   := Red;
MyComponent_HMI.Status.Green := Green;
MyComponent_HMI.Status.Blue  := Blue;
````

#### Initialize()
````METHOD PROTECTED Initialize````

In cases where a custom component contains one or many other components within, override `Initialize()` and interlock the `SUPER^.Initalize()` call with the `InitComplete` property of your subcomponent(s).  `CyclicLogic()` should also be overridden and the calls to subcomponents' `CyclicLogic()` placed within.  Through a long and complicated call chain, this pattern will ensure subcomponent(s) have initialized completely before your custom component reports `InitComplete = TRUE`.

**Example**
````
METHOD PROTECTED FINAL Initialize : BOOL;

IF NOT (MySubcomponent1.InitComplete AND MySubcomponent2.InitComplete) THEN
    RETURN;
END_IF

IF SUPER^.Initialize() THEN
    Initialize := TRUE;
END_IF
````

````
METHOD PUBLIC FINAL CyclicLogic

MySubcomponent1.CyclicLogic();
MySubcomponent2.CyclicLogic();

//My custom component's code/state machine here

SUPER^.CyclicLogic();

_Busy  := MainState <> Idle AND MainState <> Error;
_Error := MainState = Error AND MainState <> Reset;
````

#### Monitoring()
````METHOD PROTECTED Monitoring````

Override this method to add event handling to your custom component.

**Example**
````
METHOD PROTECTED Monitoring

SUPER^.Monitoring();

//ErrorID 1 - MC_MoveVelocity
IF BasicAxis.MC_MoveVelocity.Error AND NOT BasicAxisAlarms[E_BasicAxis.MoveVelocityError].bRaised THEN
    RaiseAlarmWithStrings(Alarm := BasicAxisAlarms[E_BasicAxis.MoveVelocityError], UDINT_TO_STRING(BasicAxis.ErrorID), '');
ELSIF NOT BasicAxis.MC_MoveVelocity.Error AND BasicAxisAlarms[E_BasicAxis.MoveVelocityError].bRaised THEN
    BasicAxisAlarms[E_BasicAxis.MoveVelocityError].Clear(0, 0);
END_IF

//ErrorID 2 - MC_MoveRelative
IF BasicAxis.MC_MoveRelative.Error AND NOT BasicAxisAlarms[E_BasicAxis.MoveRelativeError].bRaised THEN
    RaiseAlarmWithStrings(Alarm := BasicAxisAlarms[E_BasicAxis.MoveRelativeError], UDINT_TO_STRING(BasicAxis.MC_MoveRelative.ErrorID), '');
ELSIF NOT BasicAxis.MC_MoveRelative.Error AND BasicAxisAlarms[E_BasicAxis.MoveRelativeError].bRaised THEN
    BasicAxisAlarms[E_BasicAxis.MoveRelativeError].Clear(0, 0);
END_IF

_CurrentAlarmSeverity := F_GetMaxSeverityRaised(Alarms := BasicAxisAlarms, CurrentSeverity := CurrentAlarmSeverity);
````

#### RaiseAlarm()
````
METHOD PROTECTED RaiseAlarm
VAR_IN_OUT
    Alarm : FB_TcAlarm;
END_VAR
`````
Raises an alarm with no arguments

#### RaiseAlarmWithStrings()
````
METHOD PROTECTED RaiseAlarmWithStrings
VAR_IN_OUT
    Alarm : FB_TcAlarm;
END_VAR

VAR_INPUT
    String_1 : STRING;
    String_2 : STRING;
END_VAR
`````
Raises an alarm with optional contextual information.  In actuality the event being raised takes 3 string arguments, but the component's `Name` is automatically passed as the first argument.

#### RaiseEventWithStrings()
````
METHOD PROTECTED RaiseEventWithStrings
VAR_IN_OUT
    Alarm : FB_TcAlarm;
END_VAR

VAR_INPUT
    String_1 : STRING;
    String_2 : STRING;
END_VAR
`````
Raises an **event** with optional contextual information.  In actuality the event being raised takes 3 string arguments, but the component's `Name` is automatically passed as the first argument.  **Events** do not set the `Error` bit when they are raised.


---


## FB_PackML_BaseModule
(abstract, extends `FB_CyclicFB`, implements `I_PackML_BaseModule`, `I_PackML_Control`)

### Methods
#### General
|**Method**|**Return Type**|**Access**|**Description**|
|--|--|--|--|
|CreateEvents|null|PROTECTED|Initializes base component events|
|Initialize|BOOL|PROTECTED|Basic initialization routine|
|RegisterExternalController|BOOL|PUBLIC|Takes an instance of `I_PackML_ExternalController` and adds it to an internal collection of external controllers.  External controllers are, for example, HMI or pushbutton aggregation function blocks. |
|StateComplete|null|PROTECTED|Signal to PackML state machine sequencer that this module can advance to the next state.  This is normally called automatically by the state sequencer.|

CreateEvents()
````METHOD PROTECTED CreateEvents````

If a module has its own specific events defined, override this method to initialize them and then call `SUPER^.CreateEvents()` to initialize the base component events.

Initialize()
````METHOD PROTECTED Initialize````

The base `Initialize()` method handles some basic tasks like setting pointers, counting the number of submodules/components, and most importantly ensuring any children are completely initialized before itself returning `TRUE`.

When creating an Equipment Module, override this method and implement your own routine.  Many times it makes sense to use a state machine to make sure things are called in order and only as required.  In fact, the base `Initialize()` does this using the predefined local `SequenceState` as the indexer.  A second predefined local `DescendantSequenceState` can be used for indexing a state machine in your overridden `Initialize()`.

**Example**
````
METHOD PROTECTED FINAL Initialize : BOOL
VAR
    i : UDINT; //Generic iteration value
END_VAR

CASE DescendantSequenceState OF
    0:
        // Define the interfaces to the different subunits (Must take place before SUPER^.initialize call)
        FOR i := 1 TO SPT_PackMLBase.Parameters_PackML_Base.MAX_NO_OF_SUBMODULES DO
            ipSubModules[i] := ipSubModules_Init[i];
        END_FOR

        FOR i := 1 TO SPT_PackMLBase.Parameters_PackML_Base.MAX_NO_OF_COMPONENTS DO
            ipComponents[i] := ipComponents_Init[i];
        END_FOR

        LogModuleModeChanges    := FALSE;
        LogModuleStateChanges   := FALSE;
        DescendantSequenceState := DescendantSequenceState + 10;
    10:
        CustomModes(eMode                          := 4,
                    sName                          := 'My Custom Mode',
                    bDisableClearing               := FALSE,
                    bDisableStarting               := FALSE,
                    bDisableSuspended              := TRUE,
                    bDisableStopping               := FALSE,
                    bDisableAborting               := FALSE,
                    bDisableHolding                := TRUE,
                    bDisableHeld                   := TRUE,
                    bDisableUnholding              := TRUE,
                    bDisableSuspending             := TRUE,
                    bDisableUnsuspending           := TRUE,
                    bDisableResetting              := FALSE,
                    bDisableIdle                   := FALSE,
                    bDisableCompleting             := TRUE,
                    bDisableComplete               := TRUE,
                    bEnableUnitModeChangeStopped   := TRUE,
                    bEnableUnitModeChangeIdle      := TRUE,
                    bEnableUnitModeChangeSuspended := FALSE,
                    bEnableUnitModeChangeExecute   := TRUE,
                    bEnableUnitModeChangeAborted   := TRUE,
                    bEnableUnitModeChangeHeld      := FALSE,
                    bEnableUnitModeChangeComplete  := FALSE,
                    bError                         =>,
                    nErrorId                       =>);
    20:
        FOR i := 1 TO 4 DO
            ModeNames[i] := F_UnitModeToString(UDINT_TO_DINT(i));
        END_FOR

        DescendantSequenceState := DescendantSequenceState + 10;
    30:
        IF SUPER^.Initialize() THEN
            Initialize                 := TRUE;
        END_IF
END_CASE
````
RegisterExternalController()
````
METHOD FINAL RegisterExternalController : BOOL
VAR_INPUT
    Controller : I_PackML_ExternalController;
END_VAR
````

#### Alarm Handling
|**Method**|**Return Type**|**Access**|**Description**|
|--|--|--|--|
|AbortImmediate|null|PROTECTED|Sequence to execute when a submodule or component faults.  Ending PackML state will be `E_PMLState.ePMLState_Aborted`|
|AbortImmediateError|null|PROTECTED|Sequence to execute when a submodule or component faults.  Ending PackML state will be `E_PMLState.ePMLState_Aborted` and an event will be raised|
|HoldControlled|null|PROTECTED|Sequence to execute when a submodule or component faults.  Ending PackML state will be `E_PMLState.ePMLState_Held`|
|HoldImmediate|null|PROTECTED|Sequence to execute when a submodule or component faults.  Ending PackML state will be `E_PMLState.ePMLState_Held`|
|StopControlled|null|PROTECTED|Sequence to execute when a submodule or component faults.  Ending PackML state will be `E_PMLState.ePMLState_Stopped`|
|StopImmediate|null|PROTECTED|Sequence to execute when a submodule or component faults.  Ending PackML state will be `E_PMLState.ePMLState_Stopped`|
|SuspendControlled|null|PROTECTED|Sequence to execute when a submodule or component faults.  Ending PackML state will be `E_PMLState.ePMLState_Suspended`|
|SuspendImmediate|null|PROTECTED|Sequence to execute when a submodule or component faults.  Ending PackML state will be `E_PMLState.ePMLState_Suspended`|

**Notes**
The method which will be called on submodule or component fault depends on the severity of the event and the behavior defined by the subcomponent/component's `ParentResponseDefinitions` [property](#parentResponseDefinitions).

AbortImmediateError()
````
METHOD PROTECTED AbortImmediateError
VAR_INPUT
    Name     : STRING;
    IsModule : BOOL;
END_VAR
````
`Name` will be included in the event text.  If `IsModule` is `TRUE`, a SubModuleError is raised.  If `FALSE` a ComponentError is raised.





#### HMI
|**Method**|**Return Type**|**Access**|**Description**|
|--|--|--|--|
|AllowHMIControl|null|PROTECTED|Signal to this module that external functions via HMI should be allowed|
|BlockHMIControl|null|PROTECTED|Signal to this module that external functions via HMI should be blocked|
|HMICommunication|null|PROTECTED|Called cyclically; Handles HMI command requests|
|HMIPermissions|null|PROTECTED|Called cyclically; sets whether or not HMI commands are allowed based on current PackML mode|

**Notes**
AllowHMIControl()
````
METHOD PROTECTED FINAL AllowHMIControl
VAR_INPUT
    ThisModuleOnly : BOOL; //! If TRUE, only the PackML module itself is controllable. If FALSE, all components become controllable as well
END_VAR
````

HMICommunication()
````METHOD PROTECTED HMICommunication````

Override and `SUPER^` call this method to implement component-specific HMI commands, status, configuration items.  The base method uses a predefined local `HMICommandActive_Descendant` as an interlock to ensure only one command is fired at a time, whether it's a base command or a component-specific command.  The base method also provides `HMICommandActive_Base` for you to use in your custom method extensions.

**Example**
````
SUPER^.HMICommunication();
HMICommand_MyEquipmentModule_RT(CLK := (PackMLBaseModule_HMI.Status.HMIControlAvailable AND NOT HMICommandActive_Base) AND (MyEquipmentModule_HMI.Command.MyCommand XOR MyEquipmentModule_HMI.Command.MyOtherCommand));

//Signal to FB_PackMLBaseModule that a command is active
HMICommandActive_Descendant := PackMLBaseModule_HMI.Status.HMIControlAvailable AND (MyEquipmentModule_HMI.Command.MyCommand OR MyEquipmentModule_HMI.Command.MyOtherCommand);

//Process Momentary HMI requests
IF HMICommand_MyEquipmentModule_RT.Q THEN
    IF MyEquipmentModule_HMI.Command.MyCommand THEN
        MyCommand();
    ELSIF MyEquipmentModule_HMI.Command.MyOtherCommand THEN
        MyOtherCommand();
    END_IF
END_IF

//Update HMI status info
MyEquipmentModule_HMI.Status.Red   := Red;
MyEquipmentModule_HMI.Status.Green := Green;
MyEquipmentModule_HMI.Status.Blue  := Blue;
````

#### Monitoring
|**Method**|**Return Type**|**Access**|**Description**|
|--|--|--|--|
|ComponentMonitor|null|PROTECTED|Called cyclically; checks components for faults and calls appropriate reaction method|
|SubModuleMonitor|null|PROTECTED|Called cyclically; checks submodules for faults and calls appropriate reaction method|


#### Primary & Acting States
|**Method**|**Return Type**|**Access**|**Description**|
|--|--|--|--|
|Aborted|null|PROTECTED|Called cyclically according to PackML state; logic/sequence associated with PackML state `E_PMLState.ePMLState_Aborted`|
|Complete|null|PROTECTED|Called cyclically according to PackML state; logic/sequence associated with PackML state `E_PMLState.ePMLState_Complete`|
|Execute|null|PROTECTED|Called cyclically according to PackML state; logic/sequence associated with PackML state `E_PMLState.ePMLState_Execute`|
|Held|null|PROTECTED|Called cyclically according to PackML state; logic/sequence associated with PackML state `E_PMLState.ePMLState_Held`|
|Idle|null|PROTECTED|Called cyclically according to PackML state; logic/sequence associated with PackML state `E_PMLState.ePMLState_Idle`|
|Stopped|null|PROTECTED|Called cyclically according to PackML state; logic/sequence associated with PackML state `E_PMLState.ePMLState_Stopped`|
|Suspended|null|PROTECTED|Called cyclically according to PackML state; logic/sequence associated with PackML state `E_PMLState.ePMLState_Suspended`|
|Undefined|null|PROTECTED|Called cyclically according to PackML state; logic/sequence associated with PackML state `E_PMLState.ePMLState_Undefined`.  Should not normally be called.|
|Aborting|null|PROTECTED|Called cyclically according to PackML state; logic/sequence associated with PackML state `E_PMLState.ePMLState_Aborting`|
|Clearing|null|PROTECTED|Called cyclically according to PackML state; logic/sequence associated with PackML state `E_PMLState.ePMLState_Clearing`|
|Completing|null|PROTECTED|Called cyclically according to PackML state; logic/sequence associated with PackML state `E_PMLState.ePMLState_Completing`|
|Holding|null|PROTECTED|Called cyclically according to PackML state; logic/sequence associated with PackML state `E_PMLState.ePMLState_Holding`|
|Resetting|null|PROTECTED|Called cyclically according to PackML state; logic/sequence associated with PackML state `E_PMLState.ePMLState_Resetting`|
|Starting|null|PROTECTED|Called cyclically according to PackML state; logic/sequence associated with PackML state `E_PMLState.ePMLState_Starting`|
|Stopping|null|PROTECTED|Called cyclically according to PackML state; logic/sequence associated with PackML state `E_PMLState.ePMLState_Stopping`|
|Suspending|null|PROTECTED|Called cyclically according to PackML state; logic/sequence associated with PackML state `E_PMLState.ePMLState_Suspending`|
|Unholding|null|PROTECTED|Called cyclically according to PackML state; logic/sequence associated with PackML state `E_PMLState.ePMLState_Unholding`|
|Unsuspending|null|PROTECTED|Called cyclically according to PackML state; logic/sequence associated with PackML state `E_PMLState.ePMLState_Unsuspending`|


**Notes**
The private method `StateControl` will automatically call the method that corresponds with the module's PackML state.  These methods are typically overriden and replaced with customized machine logic.

Set `NoStateTasksToComplete` to `TRUE` to indicate to the state sequencer that there are things left to do before advancing states.  Set `StateTasksComplete` when your machine logic is completed.  Both of these variables are reinitialized when the state is advanced, so no additional management is necessary.

Call `SUPER^.`*State*() at the end of your method override so that the base method can take care of housekeeping.

**Example**
````
METHOD PROTECTED FINAL Clearing

CASE SequenceState OF
    0:
        NoStateTasksToComplete := FALSE;
        SequenceState          := SequenceState + 10;
    10:
        //Reset any alarms that get latched
        UnwindAlarms[E_Unwind.StartTimeout].Clear(0, 0);
        SequenceState := SequenceState + 10;
    20:
        // Enable here
        Axis.Enable();

        // Check enabled here
        IF Axis.Enabled THEN
            SequenceState := SequenceState + 10;
        END_IF
    30:
        StateTasksComplete := TRUE;
END_CASE

SUPER^.Clearing();
````

## FB_TraceLog
(Global--declared in library GVL `Tracing`)

Global object that is included with the reference to the `SPT_Tracing` library.  Provides methods for adding events to the trace log.  Includes throttling mechanism to limit the number of events per PLC scan (default 100 per scan; see `Parameters_Tracing`).

Automatically collects context information which is appended to the JSON attribute of the event which is raised.

**Example message**
![image](https://user-images.githubusercontent.com/18381949/207916360-9997b235-0d9d-4775-892b-533adbcc9e04.png)

**JSON attribute**
![image](https://user-images.githubusercontent.com/18381949/207916382-68c77c3b-c5bd-4fc7-9933-d21460766e5a.png)


### Methods
|**Method**|**Return Type**|**Access**|**Description**|
|--|--|--|--|
|AddEntry|null|PUBLIC|Adds a basic message to the trace log|
|AddEntryWithJson|null|PUBLIC|Adds a message to the trace log and appends a given JSON object the event attributes|

#### AddEntry()
````
METHOD PUBLIC AddEntry
VAR_INPUT
    Source  : T_MaxString;
    Message : T_MaxString;
    Flags   : UDINT;
END_VAR
````

`Source` should be used to specify where the trace message is coming from (FB name, etc.)  **This is handled automatically for you if using the wrapper methods in `FB_BaseFB`**.  `Message` is the the textual description of your event.  `Flags` has no defined purpose but can be used, for instance, to signal to listeners that this event should be highlighted or handled in a different way.


#### AddEntryWithJson()
````
METHOD PUBLIC AddEntryWithJson
VAR_INPUT
    Source  : T_MaxString;
    Message : T_MaxString;
    Flags   : UDINT;
    Json    : T_MaxString;
END_VAR
````

Behaves exactly the same way as `AddEntry()` but takes an additional argument `Json` which will be automatically appended to the JSON attribute of the event (`ExtendedInfo`).  This can be used to provide even more contextual information than is automatically provided.

# Parameters
## Parameters_Tracing
|**Parameter**|**Type**|**Default**|**Description**|
|--|--|--|--|
|TRACING_ENABLED|BOOL|TRUE|Set `FALSE` to disable all tracing functions (ex. machine in production)|
|MAX_LOG_ENTRIES_PER_SCAN|UDINT|100|Specify maximum number of messages allowed to be sent per PLC scan|

# Design Notes
Throughout the framework libraries a common pattern is used for initialization routines and how they are called.  

Most function blocks will implement `I_CyclicFB` by way of inheriting `FB_CyclicFB`.  The entry point for these function blocks is `CyclicLogic()`.  `FB_CyclicFB` already contains a local variable backing the `InitComplete` property: `_InitComplete : BOOL`.  We can utilize this in our function blocks and assure all necessary initialization steps have been carried out before executing any further code.  This can be useful, for example, to make sure pointers are initialized before referencing them.  Another example may be waiting for another function block to set a property on our function block--useful when implementing the Observer pattern.


```
IF NOT _InitComplete THEN  
    _InitComplete := Initialize();
    RETURN;
END_IF

...code to run once initialization is complete
````

# Changelog
**3.1.0**
- Added contents of SPT_Component_Base, SPT_PackML_Base, SPT_Tracing libraries

**3.0.2**
- Fixed bug in TraceWithJson()

**3.0.1**
- Added global tracing methods to FB_BaseFB

**3.0.0**
- Initial release