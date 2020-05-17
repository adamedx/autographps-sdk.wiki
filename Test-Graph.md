---
external help file: autographps-sdk-help.xml
Module Name: autographps-sdk
online version:
schema: 2.0.0
---

# Test-Graph

## SYNOPSIS
Determines without authentication whether a Graph endpoint is accessible over the network.

## SYNTAX

### currentconnection (Default)
```
Test-Graph [-RawContent] [<CommonParameters>]
```

### KnownClouds
```
Test-Graph [-Cloud <String>] [-RawContent] [<CommonParameters>]
```

### Connection
```
Test-Graph -Connection <PSObject> [-RawContent] [<CommonParameters>]
```

### CustomEndpoint
```
Test-Graph -EndpointUri <Uri> [-RawContent] [<CommonParameters>]
```

## DESCRIPTION
The Test-Graph cmdlet makes a simple GET request to a specified Graph endpoint's 'ping' URL.
If a successful (HTTP status code 200) response is received, parameters of the response are returned by the cmdlet.

## EXAMPLES

### EXAMPLE 1
```
Test-Graph
```

ADSiteName : wus
Build      : 1.0.9954.5
DataCenter : west us
Host       : agsfe_in_38
PingUri    : https://graph.microsoft.com/ping
Ring       : 5
ScaleUnit  : 002
Slice      : slicec
TimeLocal  : 1/24/2019 6:54:13 AM
TimeUtc    : 1/24/2019 6:54:13 AM

When no parameters are specified, the command targets the Graph endpoint of the current connection, in this case https://graph.microsoft.com, and outputs diagnostic information.

### EXAMPLE 2
```
Test-Graph -Cloud GermanyCloud
```

ADSiteName : dne
Build      : 1.0.9954.4
DataCenter : germany northeast
Host       : agsfe_in_3
PingUri    : https://graph.microsoft.de/ping
Ring       : 4
ScaleUnit  : 000
Slice      : slicec
TimeLocal  : 1/24/2019 7:04:06 AM
TimeUtc    : 1/24/2019 7:04:06 AM

This command targets the Graph endpoint for the Germany cloud, https://graph.microsoft.de, ando outputs its diagnostic information.

### EXAMPLE 3
```
Test-Graph -RawContent
```

{"Time-Local":"1/24/2019 7:06:20 AM","Time-UTC":"1/24/2019 7:06:20 AM","Build":"1.0.9954.5","DataCenter":"west us","Slice":"slicec","Ring":"5","ScaleUnit":"001","Host":"agsfe_in_0","ADSiteName":"wus"}

This command returns the same information as in the first example, but by specifying the RawContent parameter the command is directed not to output the response as deserialized structured objects, but in the exact format in which it was returned by Graph, in this case JSON.

## PARAMETERS

### -Cloud
Specifies that the target Graph endpoint to test is the Graph endpoint associated with cloud environment indicated by the parameter.
By default, Test-Graph makes a request against the current connection, which itself defaults to https://graph.microsoft.com, so this parameter allows the default to be overridden.

```yaml
Type: String
Parameter Sets: KnownClouds
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Connection
Specifies a Connection object returned by the New-GraphConnection command whose Graph endpoint will be accessed when making Graph requests with this Connection object.

```yaml
Type: PSObject
Parameter Sets: Connection
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -EndpointUri
Specifies an arbitrary URI as the Graph endpoint -- the URI must be an absolute URI, e.g.
https://graph.microsoft.com.

```yaml
Type: Uri
Parameter Sets: CustomEndpoint
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -RawContent
By default, the output of the cmdlet is deserialized PowerShell objects.
If this switch is specified, the output is the response JSON formatted value returned by the Graph endpoint without deserialization.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### If successful, this cmdlet returns deserialized PowerShell objects that provide diagnostic information about the Graph endpoint such as the name of the datacenter that served the request, the time of the request as seen by the system that served the response, and the host name of the system that served the response. The output may be piped to other commands including Select-Object to project specific fields or perform other additional processing.
### If the command is not successful, an HTTP status code will be surfaced in an exception. Failure indicates that the Graph endpoint may not be reachable from the system on which this cmdlet was executed, or that the Graph service is being disrupted.
## NOTES

## RELATED LINKS

[Get-GraphConnectionInfo
New-GraphConnection
Connect-Graph]()

