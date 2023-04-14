- [Overview](#overview)
- [Class Diagram](#class-diagram)
- [Interfaces](#interfaces)
  * [I_PackML_Control](#i-packml-control)
    + [Properties](#properties)
    + [Methods](#methods)
  * [I_PackML_BaseModule](#i-packml-basemodule)
    + [Properties](#properties-1)
  * [I_PackML_ExternalController](#i-packml-externalcontroller)
    + [Properties](#properties-2)
    + [Methods](#methods-1)
- [Function Blocks](#function-blocks)
  * [FB_PackML_BaseModule](#fb-packml-basemodule)
    + [Methods](#methods-2)
      - [General](#general)
      - [Alarm Handling](#alarm-handling)
      - [HMI](#hmi)
      - [Monitoring](#monitoring)
      - [Primary & Acting States](#primary---acting-states)
- [Changelog](#changelog)

# Overview
Basic structure and boilerplate code for components.  Components can be used natively within PackML Equipment Modules or by themselves in a non-PackML based project.

# Class Diagram
[![](https://mermaid.ink/img/pako:eNqVV21v4jgQ_itR7suutkUF0tJyq0pA6W2kQhHQPe0eK-QmA43q2MhJumV7_e83cZImTuwtRz8UnucZz4vH4-TF9rgPdt_2KImiq4BsBQlXzMKPu54R73Fysx6SCCbcTyhYx8f_XiIx2ns08K6H7wpzYsRZLDj9nZxbS2_8BCxewBOIIN7_XjxeDygR4RyiHWcRrFhNnnvMtbPJzR0LYrSH93SLmMTvikY8DAnzC6_XQ1MFkFFrpZW2WtVilcTBJkp9DdHwUj5-jkEwQnMzCqJRv6ZEXeLNY_aX-y1yLcIrc88kssl0mb5kfPr5_Nll6HtDPLi8LOFPtfawRokQ-Fu2gdozUj68vb2xbvg23fPRA2FbiDSs3O0mvVjO3elf1pSEUEEH8_ng2z8nrZbzw7q9rregNSNpPMXPK9hkpq-G5PMKHpC50r9F3mUvlxqZTSGoNLJUXLnTpSWrUTSvapzDVlaShiYrUmr_4WMDljYFbkq42VIH5N44g0qrS0m5w74SWmVvfSW2anS6w6KENbiPYkG8uBrVH4N7LmI3DMEPKolrqLEQXCj8F079twr4dQr0iy5ivjMYpZTBKIl2wEzOctaQBKX855eJm9sq3JBy79HASTgMExZ4JA44q5MzEGEQRchECoVGeGhkV2Ob1yq2SO6zfdGRstwB2zbBWr4jCkTUhalfCrEBVmsyfgYvqWHpZkrjP6sgUNW161PVDGcExA2v2K9CA_LdTgvq97MhzeCa-I49FJEraKRf5A4X2AQsW6TEj_NR0eiD42zMvOHV0gpIj0U6ydUWcHFvA0KDX1gqKx3PamXkSGpsyqc5bCMcG7g36mR5W0M7kio3lXLWF7OllY4Ba7nfQVSc-Fd1mv0_y6pt7QZTFgCWhCDkoalOmq8g7jku27dOrBJ12YYj1K5AfxPBcNsQ7ZSgnD4IdUtohJ7xcFJEHW2QtVvtkCDlcVurM8_IlkTaxUa8nFolkZ42nYHEdQZ582ud5JTObMrLx0pthSrX8SH1gYp-7bIn7HLfwM4ETjovXcAgmJAA70lGmAdGBUsINZB3EYj0y9ScmTxsSlpLr1tckk8dQ29XHyEOMLaPbKxUSAIfXz2kfmXHD4CPW3Yfv_pEPK7sFUt1JIn5Ys88ux-LBI7sZOdjgPmbit3fEBohuiPM7r_Yz3b_4qzV7px32r3zi_aF4_TOjuy93e-ctpx2t9c9O213ndMT5_z1yP7FOS5w0kJhr93r9pxux-ldnJ_J1b5LMnOJzYP3ziR_UUr_vf4HxKL8XQ)](https://mermaid.live/edit#pako:eNqVV21v4jgQ_itR7suutkUF0tJyq0pA6W2kQhHQPe0eK-QmA43q2MhJumV7_e83cZImTuwtRz8UnucZz4vH4-TF9rgPdt_2KImiq4BsBQlXzMKPu54R73Fysx6SCCbcTyhYx8f_XiIx2ns08K6H7wpzYsRZLDj9nZxbS2_8BCxewBOIIN7_XjxeDygR4RyiHWcRrFhNnnvMtbPJzR0LYrSH93SLmMTvikY8DAnzC6_XQ1MFkFFrpZW2WtVilcTBJkp9DdHwUj5-jkEwQnMzCqJRv6ZEXeLNY_aX-y1yLcIrc88kssl0mb5kfPr5_Nll6HtDPLi8LOFPtfawRokQ-Fu2gdozUj68vb2xbvg23fPRA2FbiDSs3O0mvVjO3elf1pSEUEEH8_ng2z8nrZbzw7q9rregNSNpPMXPK9hkpq-G5PMKHpC50r9F3mUvlxqZTSGoNLJUXLnTpSWrUTSvapzDVlaShiYrUmr_4WMDljYFbkq42VIH5N44g0qrS0m5w74SWmVvfSW2anS6w6KENbiPYkG8uBrVH4N7LmI3DMEPKolrqLEQXCj8F079twr4dQr0iy5ivjMYpZTBKIl2wEzOctaQBKX855eJm9sq3JBy79HASTgMExZ4JA44q5MzEGEQRchECoVGeGhkV2Ob1yq2SO6zfdGRstwB2zbBWr4jCkTUhalfCrEBVmsyfgYvqWHpZkrjP6sgUNW161PVDGcExA2v2K9CA_LdTgvq97MhzeCa-I49FJEraKRf5A4X2AQsW6TEj_NR0eiD42zMvOHV0gpIj0U6ydUWcHFvA0KDX1gqKx3PamXkSGpsyqc5bCMcG7g36mR5W0M7kio3lXLWF7OllY4Ba7nfQVSc-Fd1mv0_y6pt7QZTFgCWhCDkoalOmq8g7jku27dOrBJ12YYj1K5AfxPBcNsQ7ZSgnD4IdUtohJ7xcFJEHW2QtVvtkCDlcVurM8_IlkTaxUa8nFolkZ42nYHEdQZ582ud5JTObMrLx0pthSrX8SH1gYp-7bIn7HLfwM4ETjovXcAgmJAA70lGmAdGBUsINZB3EYj0y9ScmTxsSlpLr1tckk8dQ29XHyEOMLaPbKxUSAIfXz2kfmXHD4CPW3Yfv_pEPK7sFUt1JIn5Ys88ux-LBI7sZOdjgPmbit3fEBohuiPM7r_Yz3b_4qzV7px32r3zi_aF4_TOjuy93e-ctpx2t9c9O213ndMT5_z1yP7FOS5w0kJhr93r9pxux-ldnJ_J1b5LMnOJzYP3ziR_UUr_vf4HxKL8XQ)

# Interfaces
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

# Function Blocks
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

# Changelog
**THIS LIBRARY DEPRECATED**

**3.0.3**
- Added ControlSource callback to property setters.  ModeCommand / StateCommand now notify all registered ControlSource(s) that a mode/state command has taken place 
- Added display texts 
- Added the {0} - to the 3 base alarm translation texts 
- Fix Alarm handling methods to change state 
- Removed all use of E_PMLProtectedUnitMode 
- Added default action to the Alarm handling 
- **BREAKING CHANGE!!**
  - Existing projects based on this library must change the UNIT_MODE_DEFAULT parameter to a member of E_PMLUnitMode enumeration 
![image](https://user-images.githubusercontent.com/18381949/219169509-95820d18-55cf-4f57-8d6c-52ef6c78bf06.png)


**3.0.2**
- Removed unused library reference (Tc3_System)

**3.0.1**
- Added RaiseAlarmWithStrings() method--name of module will be appended automatically

**3.0.0**
- Initial release