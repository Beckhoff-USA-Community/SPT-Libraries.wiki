- [Overview](#overview)
- [Interfaces](#interfaces)
  * [I_TraceListener](#i-tracelistener)
    + [Methods](#methods)
- [Function Blocks](#function-blocks)
  * [FB_FIFO_ULINT_Array](#fb-fifo-ulint-array)
    + [Properties](#properties)
    + [Methods](#methods-1)
      - [AddEntry()](#addentry--)
      - [RemoveEntry()](#removeentry--)
  * [FB_TraceListenerBase](#fb-tracelistenerbase)
    + [Methods](#methods-2)
  * [FB_MessageListener](#fb-messagelistener)
    + [Properties](#properties-1)
- [Functions](#functions)
  * [F_ApplyScaling](#f-applyscaling)
- [DUTs](#duts)
  * [ST_ScalingParameters](#st-scalingparameters)
- [Changelog](#changelog)

# Overview
Miscellaneous functions and function blocks for a variety of common tasks.

# Interfaces
## I_TraceListener

Defines basic required functionality trace listener function blocks

### Methods
|**Method**|**Return Type**|**Access**|**Description**|
|--|--|--|--|
|OnTraceReceived|null|PUBLIC|Callback which is fired when a trace message has been sent to the event log|

# Function Blocks
## FB_FIFO_ULINT_Array
### Properties
|**Property**|**Type**|**Access**|**Description**|
|--|--|--|--|
|EntryCount|DINT|RO|Number of entries currently in buffer|
|LastInValue|ULINT|RO|Newest value in buffer|
|NextOutValue|ULINT|RO|Oldest value in buffer|

### Methods
|**Method**|**Return Type**|**Access**|**Description**|
|--|--|--|--|
|AddEntry|BOOL|PUBLIC|Adds a value to the buffer|
|RemoveEntry|BOOL|PUBLIC|Removes the oldest value from the buffer|

#### AddEntry()
````
METHOD AddEntry : BOOL

VAR_INPUT
    Entry : ULINT;
END_VAR
````

Adds `Entry` to the buffer.  Returns `TRUE` on success, `FALSE` if buffer is full.

#### RemoveEntry()
````METHOD RemoveEntry : BOOL````

Removes the oldest value from the buffer.  Returns `TRUE` on success, `FALSE` if buffer was already empty.


## FB_TraceListenerBase
(Abstract, extends `FB_CyclicFB`, implements `I_TraceListener`)

Base trace log listener block which can be inherited to provide alternate means of relaying trace messages.  Contains local instance of `FB_MessageListener` which will automatically handle event filtering.

### Methods
|**Method**|**Return Type**|**Access**|**Description**|
|--|--|--|--|
|OnTraceReceived|null|PUBLIC|Abstract callback method to be overridden to implement alternate event handling|


## FB_MessageListener
(`FINAL`, extends `Tc3_EventLogger.FB_ListenerBase2`)

Internal function block whose purpose is to listen to the event logger, filtering only trace messages.  Parses events into `ST_TraceMessage` which is then passed up to the parent function block via callback (`FB_TraceListenerBase`).

### Properties
|**Property**|**Type**|**Access**|**Description**|
|--|--|--|--|
|Listener|I_TraceListener|RW|Function block who should receive callback when event is raised|



# Functions
## F_ApplyScaling
Generic analog scaling function
````
FUNCTION F_ApplyScaling : LREAL
VAR_INPUT
	X : LREAL;
	Parameters : ST_ScalingParameters;
END_VAR
````

# DUTs
## ST_ScalingParameters
````
TYPE ST_ScalingParameters :
    STRUCT
        Input_Minimum  : LREAL := 0;
        Input_Maximum  : LREAL := 100;
        Output_Minimum : LREAL := 0;
        Output_Maximum : LREAL := 4096;
    END_STRUCT
END_TYPE
````


# Changelog
**3.0.2**
- Moved Tracing listener interfaces and function blocks from SPT_Tracing
- Added FB_SimpleRateLimiter

**3.0.1**
- Added analog scaling function F_ApplyScaling

**3.0.0**
- Initial release