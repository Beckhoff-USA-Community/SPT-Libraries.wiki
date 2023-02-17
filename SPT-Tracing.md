# Table of contents

- [Overview](#overview)
- [Class Diagram](#class-diagram)
- [Interfaces](#interfaces)
  * [I_TraceListener](#i-tracelistener)
    + [Methods](#methods)
- [Function Blocks](#function-blocks)
  * [FB_TraceLog](#fb-tracelog)
    + [Methods](#methods-1)
      - [AddEntry()](#addentry--)
      - [AddEntryWithJson()](#addentrywithjson--)
  * [FB_TraceListenerBase](#fb-tracelistenerbase)
    + [Methods](#methods-2)
  * [FB_MessageListener](#fb-messagelistener)
    + [Properties](#properties)
- [Parameters](#parameters)
  * [Parameters_Tracing](#parameters-tracing)
- [Changelog](#changelog)

# Overview
Provides a standard way to log debug messages.  Typically should not be used directly--wrapper methods are already defined in `FB_BaseFB` (SPT Base Types).  Also provides a base listener function block with which you can implement different ways of outputting trace messages (MQTT, database, etc.).

# Class Diagram
[![](https://mermaid.ink/img/pako:eNqVVGFvmzAQ_SvIn1ItjQJJaUBVpCRtpkzJOg2mSRNS5JkrRQM7sk0VmuW_z0DYMJRK8xeje3fv3Z2POyHCQkAuIgkW4j7GEcdpQANqqLNe7n2OCWxjIYECX2IBxmj0e25sdOAd9-tr5a6QVU6SmKyX77qyAtiBEDjqctcMdQYdxlbgX-mmiFV5t_IvpT2_Ml5o6iaUjenQnCqwOHd3PpnsH16Ayi2LIuDzeQWeOxR1ylq098U3yvr9_ACiJ7iVsEawoRL4k0Lr2OJ8eKRlxFcgEL9AOGiVZ1zuqzflWs56vpJnRDa1DH-_w0dlj2lk-HEKQuL00IN7LOMEesAVU7UcZQP9dr_57BsewXTFMtpF1gmORA_bv5eUgdSQT4LRvkeqGs0ireiP28flYqs1eBGGD1TyfHD1hvF7LJ8LkUGzvx2p1sRqiuuY4qR_lDq_jxa8-CmkctBeSUukOVn_N5VoiFLgKY5DtTXKkADJZ0ghQK76DDH_FaCAnpUfziTzckqQq0YGhig7hFjCZckg9wknQlkPmCL3hI7Itcb2yLZMy3SmE8ccO9Z0iHLkmo6lzPatad3O7Kk5nt2ch-iVMUUxHtnOzHQmtu1MTMe8sWYl348SrEQhjCXju8uWK67zH0mGh2g?type=png)](https://mermaid.live/edit#pako:eNqVVGFvmzAQ_SvIn1ItjQJJaUBVpCRtpkzJOg2mSRNS5JkrRQM7sk0VmuW_z0DYMJRK8xeje3fv3Z2POyHCQkAuIgkW4j7GEcdpQANqqLNe7n2OCWxjIYECX2IBxmj0e25sdOAd9-tr5a6QVU6SmKyX77qyAtiBEDjqctcMdQYdxlbgX-mmiFV5t_IvpT2_Ml5o6iaUjenQnCqwOHd3PpnsH16Ayi2LIuDzeQWeOxR1ylq098U3yvr9_ACiJ7iVsEawoRL4k0Lr2OJ8eKRlxFcgEL9AOGiVZ1zuqzflWs56vpJnRDa1DH-_w0dlj2lk-HEKQuL00IN7LOMEesAVU7UcZQP9dr_57BsewXTFMtpF1gmORA_bv5eUgdSQT4LRvkeqGs0ireiP28flYqs1eBGGD1TyfHD1hvF7LJ8LkUGzvx2p1sRqiuuY4qR_lDq_jxa8-CmkctBeSUukOVn_N5VoiFLgKY5DtTXKkADJZ0ghQK76DDH_FaCAnpUfziTzckqQq0YGhig7hFjCZckg9wknQlkPmCL3hI7Itcb2yLZMy3SmE8ccO9Z0iHLkmo6lzPatad3O7Kk5nt2ch-iVMUUxHtnOzHQmtu1MTMe8sWYl348SrEQhjCXju8uWK67zH0mGh2g)

---
# Interfaces
## I_TraceListener

Defines basic required functionality trace listener function blocks

### Methods
|**Method**|**Return Type**|**Access**|**Description**|
|--|--|--|--|
|OnTraceReceived|null|PUBLIC|Callback which is fired when a trace message has been sent to the event log|


---
# Function Blocks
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

---
# Parameters
## Parameters_Tracing
|**Parameter**|**Type**|**Default**|**Description**|
|--|--|--|--|
|TRACING_ENABLED|BOOL|TRUE|Set `FALSE` to disable all tracing functions (ex. machine in production)|
|MAX_LOG_ENTRIES_PER_SCAN|UDINT|100|Specify maximum number of messages allowed to be sent per PLC scan|


---
# Changelog
**3.0.2**
- Fixed issue where only one trace message per scan was being sent
- Pinned tracing event classes to separate TMC file

**3.0.1**
- Changed base tracing event definition to include context info in message text vs JSON attribute

**3.0.0**
- Initial release