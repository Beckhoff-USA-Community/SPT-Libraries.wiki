- [Overview](#overview)
- [Functions](#functions)
  * [F_ClearAllEventsInClass](#f-clearalleventsinclass)
  * [F_CreateAllEventsInClass](#f-createalleventsinclass)
  * [F_GetMaxSeverityRaised](#f-getmaxseverityraised)
  * [F_RaiseAlarm](#f-raisealarm)
  * [F_RaiseAlarmAndSetFlags](#f-raisealarmandsetflags)
  * [F_RaiseAlarmWithStringParameters](#f-raisealarmwithstringparameters)
  * [F_RaiseAlarmWithStringsAndFlags](#f-raisealarmwithstringsandflags)
- [Changelog](#changelog)

# Overview
Contain helper functions for interacting with the Tc3_EventLogger library.

# Functions
## F_ClearAllEventsInClass
````
FUNCTION F_ClearAllEventsInClass
VAR_IN_OUT
    Alarms : ARRAY[*] OF FB_TcAlarm; //! Array of Alarms to be defined
END_VAR
````

Clears any events within `Alarms` that may have been raised.

## F_CreateAllEventsInClass
````
FUNCTION F_CreateAllEventsInClass
VAR_IN_OUT
    Alarms : ARRAY[*] OF FB_TcAlarm; //! Array of Alarms to be defined
END_VAR

VAR_INPUT
    ClassSize  : UDINT;                   //! Size in bytes of the event class
    pInitEvent : POINTER TO TcEventEntry; //! Address of first event in Event Class (Should be the InitReferenceEvent)
    Prefix     : STRING;                  //! String Prefix for the Event Message -- Usually the Module ID and Name
END_VAR
````
Initializes all instances of `FB_TcAlarm` within `Alarms`.  See [BT-2922840077-220922-1646.pdf](/.attachments/BT-2922840077-220922-1646-11110c36-5b15-4944-bcf1-b15ff7152cb6.pdf).

## F_GetMaxSeverityRaised 
````
FUNCTION F_GetMaxSeverityRaised : TcEventSeverity //! Maximum severity
VAR_IN_OUT
    Alarms : ARRAY[*] OF FB_TcAlarm; //! Events to compare against
END_VAR

VAR_INPUT
    CurrentSeverity : TcEventSeverity; //! Current severity of module alarm
END_VAR
````

Returns the highest severity level of any events currently raised within `Alarms`.

## F_RaiseAlarm
````
FUNCTION F_RaiseAlarm
VAR_IN_OUT
    Alarm : FB_TcAlarm; //! Alarm to be raised
END_VAR
````

Raises event associated with `Alarm`.

## F_RaiseAlarmAndSetFlags
````
FUNCTION F_RaiseAlarmAndSetFlags
VAR_IN_OUT
    Alarm     : FB_TcAlarm; //! Alarm to be raised
    ErrorFlag : BOOL;       //! Error flag to set (VAR_IN_OUT, put the variable you want the function to SET here)
    ErrorID   : UDINT;      //! Error ID to set (VAR_IN_OUT, put the variable you want the function to SET here) - Will be set using the ID of the given fbAlarm
END_VAR
````

Raises event associated with `Alarm`, sets `ErrorFlag` to `TRUE`, and copies the eventID associated with `Alarm` into `ErrorID`. 

## F_RaiseAlarmWithStringParameters
````
FUNCTION F_RaiseAlarmWithStringParameters
VAR_IN_OUT
    Alarm : FB_TcAlarm; //! Alarm to be raised
END_VAR

VAR_INPUT
    String_1 : STRING; //! First string parameter
    String_2 : STRING; //! Second string parameter
    String_3 : STRING; //! Third string parameter
END_VAR
````

Raises event associated with `Alarm` and passes `String_n` as arguments for contextual information. 


## F_RaiseAlarmWithStringsAndFlags
````
FUNCTION F_RaiseAlarmWithStringsAndFlags
VAR_IN_OUT
    Alarm     : FB_TcAlarm; //! Alarm to be raised
    ErrorFlag : BOOL;       //! Error flag to set (VAR_IN_OUT, put the variable you want the function to SET here)
    ErrorID   : UDINT;      //! Error ID to set (VAR_IN_OUT, put the variable you want the function to SET here) - Will be set using the ID of the given fbAlarm
END_VAR

VAR_INPUT
    String_1 : STRING; //! First string parameter
    String_2 : STRING; //! Second string parameter
    String_3 : STRING; //! Third string parameter
END_VAR

````

Raises event associated with `Alarm`, sets `ErrorFlag` to `TRUE`, and copies the eventID associated with `Alarm` into `ErrorID`.  `String_n` are passed as arguments for contextual information. 

# Changelog

**3.0.0**
- Initial release



