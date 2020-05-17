---
external help file: autographps-sdk-help.xml
Module Name: autographps-sdk
online version:
schema: 2.0.0
---

# Get-GraphConnectionInfo

## SYNOPSIS
Retrieves information about the endpoint and credentials of the current or specified Graph.

## SYNTAX

```
Get-GraphConnectionInfo [[-Graph] <Object>] [<CommonParameters>]
```

## DESCRIPTION
To access Microsoft Graph, the module's commands maintain a state known as a "Graph" that contains information on how to connect to the Graph.
This connection information includes the following information:

* The nedpoint URI used to access the Graph, e.g.
https://graph.microsoft.com
* The AppId of the Aure Active Directory application used to obtain an access token for the endpoint URI
* The access token used to access the Graph if one has already been granted.

The Get-GraphConnectionInfo command returns a structure that represents the information described above.

## EXAMPLES

### EXAMPLE 1
```
Get-GraphConnectionInfo
```

AppId      : 9825d80c-5aa0-42ef-bf13-61e12116704c
Endpoint   : https://graph.microsoft.com/
User       : jones@blackbelt.org
Status     : Online
Connection : @{ScriptClass=; NoBrowserUI=False; Scopes=System.String\[\]; Connected=True; Identity=; GraphEndpoint=; Status=Online;
             PSTypeName=GraphConnection}

## PARAMETERS

### -Graph
By default, Get-GraphConnectionInfo returns information about the current Graph; the Graph parameter allows this to be overridden so that information may be returned about an arbitrary Graph.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### A PSCustomObject that contains the following fields:
### * AppId: The Azure Active Directory AppId of the Graph. By default, this is the AppId of the AutoGraphPS application as registered with Azure.
### * Endpoint: The URI endpoint of the Microsoft Graph service instance, e.g.https://graph.microsoft.com
### * User: If the user has signed in, this is the user principal name of the user, i.e. user@domain.com
### * Status: The value Online or Offline, which can be set with Set-GraphConnectionStatus
### * Connection: The full GraphConnection PSCustomObject that can be used with the Connection parameter of commands like Get-GraphResource, Connect-Graph, etc.
## NOTES
In this module, there are no commands to create or find new Graph objects; the module does export interfaces for use in building commands that do this.
So by default there is only one active Graph, and it points to the v1.0 Graph API version.
Commands such as Get-GraphResource and Invoke-GraphRequest allow you to override the API version with a Version parameter while continuing to use the current Graph's connection information to access the Graph service.

## RELATED LINKS

[Connect-Graph
New-GraphConnection]()

