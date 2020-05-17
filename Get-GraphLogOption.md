---
external help file: autographps-sdk-help.xml
Module Name: autographps-sdk
online version:
schema: 2.0.0
---

# Get-GraphLogOption

## SYNOPSIS
Sets options related to logging of the requests made by this module.

## SYNTAX

```
Get-GraphLogOption [<CommonParameters>]
```

## DESCRIPTION
When a command such as Get-GraphResource or Invoke-GraphRequest issues a request to the Graph, the details of that request, including the
URI, http method, headers, along with details of the response are recorded as entries in a log.
The Get-GraphLogOption command
returns information about the configfuration of the module's logging behavior including the level of logging and the maximum number
of entries to record in the log.

## EXAMPLES

### EXAMPLE 1
```
Get-GraphLogOption
```

LogLevel MaximumSize
-------- -----------
   Basic       32767

This example shows how the logging configuration as an object is displayed.

## PARAMETERS

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### Returns an object with the following properties:
### * LogLevel: This is set to a string that represents the logging level. See the documentation for the
###   Set-GraphLogOption command for valid values of this property
### * MaximumSize: Gets the currently configured maximum number of log entries that will be stored in the log.
## NOTES

## RELATED LINKS

[Get-GraphLog
Set-GraphLogOption
Clear-GraphLog
Get-GraphResource
Invoke-GraphRequest]()

