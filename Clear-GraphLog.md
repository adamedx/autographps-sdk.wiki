---
external help file: autographps-sdk-help.xml
Module Name: autographps-sdk
online version:
schema: 2.0.0
---

# Clear-GraphLog

## SYNOPSIS
Clears the log maintained by this module of requests to and responses from the Graph.

## SYNTAX

```
Clear-GraphLog [<CommonParameters>]
```

## DESCRIPTION
When a command such as Get-GraphResource or Invoke-GraphRequest issues a request to the Graph, the details of that request, including the
URI, http method, headers, along with details of the response are recorded as entries in a log.
To clear this data from the log
so that it is no longer accessible from the Get-GraphLog command, invoke Clear-GraphLog.

## EXAMPLES

### EXAMPLE 1
```
Clear-GraphLog
```

This clears all entries from the log.
A subsequent invocation of Get-GraphLog will then return nothing.

## PARAMETERS

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### This command produces no output.
## NOTES

## RELATED LINKS

[Get-GraphLogOption
Set-GraphLogOption
Get-GraphResource
Invoke-GraphRequest]()

