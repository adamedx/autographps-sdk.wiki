---
external help file: autographps-sdk-help.xml
Module Name: autographps-sdk
online version:
schema: 2.0.0
---

# Get-GraphLog

## SYNOPSIS
Retrieves a log of the all of the REST requests to the Graph and associated responses issued by this module in the PowerShell session.

## SYNTAX

### newest (Default)
```
Get-GraphLog [[-Newest] <Object>] [-Skip <Object>] [-StatusFilter <String>] [<CommonParameters>]
```

### oldest
```
Get-GraphLog -Oldest <Object> [-Skip <Object>] [-StatusFilter <String>] [<CommonParameters>]
```

### all
```
Get-GraphLog [-StatusFilter <String>] [-All] [<CommonParameters>]
```

## DESCRIPTION
When a command such as Get-GraphResource or Invoke-GraphRequest issues a request to the Graph, the details of that request, including the
URI, http method, headers, along with details of the response are recorded as entries in a log.
The Get-GraphLog command returns a collection
of log entries, where each request is a log entry.
This command is useful for troubleshooting / diagnosis, analyzing performance, or
simply exploring and understanding the Graph protocol.

Entries are returned by this command in chronolgical order.
The results of the command may be piped to other PowerShell commands such as
Sort-Object to provide other sort orders, filtering, projected properties, or formatting of the log entries.

The Clear-GraphLog command may be used to remove all entries from the log.
The Set-GraphLogOption command may also be used
to disable logging altogether.

## EXAMPLES

### EXAMPLE 1
```
Get-GraphLog
```

RequestTimestamp              StatusCode Method Uri
----------------              ---------- ------ ---
10/21/2019 9:50:11 PM -07:00         200 GET    https://graph.microsoft.com/ping
10/21/2019 9:51:33 PM -07:00         200 GET    https://graph.microsoft.com/v1.0/me
10/21/2019 9:54:18 PM -07:00         201 POST   https://graph.microsoft.com/beta/applications
10/21/2019 9:54:25 PM -07:00         204 PATCH  https://graph.microsoft.com/beta/applications/4b44df3-8248-4cc9-bfc6-2b9...
10/21/2019 9:54:29 PM -07:00         200 GET    https://graph.microsoft.com/beta/servicePrincipals?$select=id&$filter=app...
10/21/2019 10:14:31 PM -07:00        404 GET    https://graph.microsoft.com/v1.0/me/messages
10/21/2019 10:14:54 PM -07:00        200 GET    https://graph.microsoft.com/v1.0/users

This shows a sequence of the 20 most recent calls issued from AutoGraphPS.
To see more than just the 20 most recent, use
the Oldest, Newest, or All options.

### EXAMPLE 2
```
Get-GraphLog -Newest 3
```

RequestTimestamp              StatusCode Method Uri
----------------              ---------- ------ ---
10/21/2019 10:14:11 PM -07:00        200 GET    https://graph.microsoft.com/ping
10/21/2019 10:14:31 PM -07:00        404 GET    https://graph.microsoft.com/v1.0/me/messages
10/21/2019 10:14:54 PM -07:00        200 GET    https://graph.microsoft.com/v1.0/users

This shows the newest 3 messages in the log.

### EXAMPLE 3
```
Get-GraphLog -Oldest 3 | Select  StatusCode, Method, ResourceUri
```

StatusCode Method ResourceUri
---------- ------ -----------
       200 GET    ping
       404 GET    me/messages
       200 GET    users

This shows the oldest 3 entries, and pipes the output to select to project specific fields

### EXAMPLE 4
```
Get-GraphLog -StatusFilter Error
```

2019.11.04 21:59:54\> get-graphlog -StatusFilter Error

RequestTimestamp            StatusCode Method Uri
----------------            ---------- ------ ---
11/4/2019 9:59:11 PM -08:00        404 GET    https://graph.microsoft.com/v1.0/me/applications
11/4/2019 9:59:47 PM -08:00        400 GET    https://graph.microsoft.com/v1.0/me2

In this example, the StatusFilter parameter is specified with the value Error so that only failed requests are returned by the command.

## PARAMETERS

### -Newest
The Newest parameter specifies the maximum number of log entries to return from the command, and that those entries must be
the newest such entries.
This parameter may be specified as the first parameter without an explicit name, and its default
value is 20.

```yaml
Type: Object
Parameter Sets: newest
Aliases:

Required: False
Position: 1
Default value: 20
Accept pipeline input: False
Accept wildcard characters: False
```

### -Oldest
This parameter is similar to Newest, except that the oldest set of entries of the size specified by this parameter are returned.

```yaml
Type: Object
Parameter Sets: oldest
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Skip
This specifies the number of entries to skip.

```yaml
Type: Object
Parameter Sets: newest, oldest
Aliases:

Required: False
Position: Named
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -StatusFilter
Filters the kinds of requests emitted by their status:
  * None (default): there is no filter; requests of any status are emitted
  * Error: only failed requests (e.g.
400s, 500s, etc.) are emitted
  * Success: only successful requests are emitted

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -All
To retrieve all of the entries in the log without needing to know how many entries exist, specify the parameter.

```yaml
Type: SwitchParameter
Parameter Sets: all
Aliases:

Required: True
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### A collection of log entries sorted chronologically where each entry contains request and response details.
## NOTES
The request log is currently implemented as a circular, in-memory log.
The log is configured with a maximum log size that determines the
maximum number of log entries (one per request) stored in the log.
This setting may be managed via the Get-GraphLogOption and
Set-GraphLogOption commands.

When the log has reached its maximum capacity, the next request that is logged will overwrite the earliest request in the log.

## RELATED LINKS

[Format-GraphLog
Set-GraphLogOption
Get-GraphLogOption
Clear-GraphLog
Get-GraphResource
Invoke-GraphRequest
Test-Graph]()

