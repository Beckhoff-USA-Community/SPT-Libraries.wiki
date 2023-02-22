- [Overview](#overview)
- [Function Blocks](#function-blocks)
  * [FB_ResetRoutine_CoEDrive](#fb-resetroutine-coedrive)
  * [FB_ResetRoutine_SoEDrive](#fb-resetroutine-soedrive)
- [Changelog](#changelog)

# Overview
Collection of reset sequences that can be applied to function blocks implementing `I_BasicAxis`.  All function blocks implement `I_MotionSequence` and therefore only basic parameterization is required.  Sequencing and axis assignment occurs in the property setter of the consuming `I_BasicAxis` implementation.

# Function Blocks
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

# Changelog
**3.0.2**
- Fixed issue in AX5000 reset where MC_Reset was not called with Execute:=TRUE

**3.0.1**
- Changed base class from FB_BaseFB to FB_CyclicFB
- Moved state machine logic from FB body to CyclicLogic() method

**3.0.0**
- Initial release