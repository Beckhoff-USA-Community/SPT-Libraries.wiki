- [Table of contents](#table-of-contents)
- [Class Diagram](#class-diagram)
- [Interfaces](#interfaces)
  * [I_BaseFB](#i-basefb)
  * [I_CyclicFB](#i-cyclicfb)
- [Function Blocks](#function-blocks)
  * [FB_BaseFB](#fb-basefb)
    + [Methods](#methods)
      - [Trace()](#trace--)
      - [TraceWithJson()](#tracewithjson--)
  * [FB_CyclicFB](#fb-cyclicfb)
- [Design Notes](#design-notes)
- [Changelog](#changelog)

# Class Diagram
[![](https://mermaid.ink/img/pako:eNqNUtFugjAU_RVzn7YMCYgtSozJ0JmQuPmw7WUhWbpSHRlQU0oy5vh3KwV06sPuS9tzzj3npu0OKI8YeEATkufzmGwEScOspyp490nOFn6v3_-dqtOspElMF75mF35Lm2ZNNydVnaDt0A5dxyXfWBwTtKSeqbPeafBQk0mQSSbWhLLp9Ajf-avVsucXeXmOPQjBxQn4Og-eXjQazDVenae20_w3N8hiOePpNmGSnXDaZsk3Mb25vRrVXcyfpPuPXApCZRt02XR1wKttYEDKREriSL10LQ9BfrKUheCpbUTEVwhhVikdKSR_LjMKnhQFM6DYRkSy5mOAtyZJrtAtycDbwTd4A9syxw620QA5o6FrjZABJXh9bJkOdm00dMbYsjHClQE_nCuLg37kDl1njJCFbGy5td9bTepQFsWSi8fmZx6Wag8ZccWJ)](https://mermaid.live/edit#pako:eNqNUtFugjAU_RVzn7YMCYgtSozJ0JmQuPmw7WUhWbpSHRlQU0oy5vh3KwV06sPuS9tzzj3npu0OKI8YeEATkufzmGwEScOspyp490nOFn6v3_-dqtOspElMF75mF35Lm2ZNNydVnaDt0A5dxyXfWBwTtKSeqbPeafBQk0mQSSbWhLLp9Ajf-avVsucXeXmOPQjBxQn4Og-eXjQazDVenae20_w3N8hiOePpNmGSnXDaZsk3Mb25vRrVXcyfpPuPXApCZRt02XR1wKttYEDKREriSL10LQ9BfrKUheCpbUTEVwhhVikdKSR_LjMKnhQFM6DYRkSy5mOAtyZJrtAtycDbwTd4A9syxw620QA5o6FrjZABJXh9bJkOdm00dMbYsjHClQE_nCuLg37kDl1njJCFbGy5td9bTepQFsWSi8fmZx6Wag8ZccWJ)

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

---
# Design Notes
Throughout the framework libraries a common pattern is used for initialization routines and how they are called.  

Most function blocks will implement `I_CyclicFB` by way of inheriting `FB_CyclicFB`.  The entry point for these function blocks is `CyclicLogic()`.  `FB_CyclicFB` already contains a local variable backing the `InitComplete` property: `_InitComplete : BOOL`.  We can utilize this in our function blocks and assure all necessary initialization steps have been carried out before executing any further code.  This can be useful, for example, to make sure pointers are initialized before referencing them.  Another example may be waiting for another function block to set a property on our function block--useful when implementing the Observer pattern.


```
IF NOT _InitComplete THEN  
    _InitComplete := Initialize();
    RETURN;
END_IF

...code to run once initialization is complete
```

# Changelog
**3.0.2**
- Fixed bug in TraceWithJson()

**3.0.1**
- Added global tracing methods to FB_BaseFB

**3.0.0**
- Initial release