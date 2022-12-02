- [Overview](#overview)
- [Function Blocks](#function-blocks)
  * [FB_FIFO_ULINT_Array](#fb-fifo-ulint-array)
    + [Properties](#properties)
    + [Methods](#methods)
      - [AddEntry()](#addentry--)
      - [RemoveEntry()](#removeentry--)
- [Functions](#functions)
  * [F_ApplyScaling](#f-applyscaling)
- [DUTs](#duts)
  * [ST_ScalingParameters](#st-scalingparameters)
- [Changelog](#changelog)

# Overview
Miscellaneous functions and function blocks for a variety of common tasks.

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
**3.0.1**
- Added analog scaling function F_ApplyScaling

**3.0.0**
- Initial release