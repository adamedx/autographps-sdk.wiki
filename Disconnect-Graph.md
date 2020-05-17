---
external help file: autographps-sdk-help.xml
Module Name: autographps-sdk
online version:
schema: 2.0.0
---

# Disconnect-Graph

## SYNOPSIS
Removes cached access token credential information from the Connection object of the current Graph so that a new token must be acquired to access the Graph through the Connection

## SYNTAX

```
Disconnect-Graph [[-Connection] <Object>] [<CommonParameters>]
```

## DESCRIPTION
The Connect-Graph command explicitly invokes a sign-in for a Connection object such as that for the current Graph in order to obtain an access token that can then be used to make REST calls to the Graph.
All commands that access the Graph service do this implicitly as well.
The Disconnect-Graph command removes the acquired credential so that a new credential must be re-acquired before a successful request can be made to Graph.

If the Connection has no associated credential, the command has no effect and succeeds.

## EXAMPLES

### EXAMPLE 1
```
Disconnect-Graph
```

This command disconnects the current Graph's connection.
Any subsequent Graph acccess will be preceded by a credential acquisition such as an interactive sign-in for delegated authentication scenarios or a non-interactive flow using a private key for app-only flows.

## PARAMETERS

### -Connection
By default, Disconnect-Graph operates on the Connection object associated with the default Graph.
To disconnect a connection other than the default, specify this parameter with a Connection object like that returned by the New-GraphConnection command.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### None.
## NOTES

## RELATED LINKS

[Connect-Graph
New-GraphConnection
Get-GraphConnectionInfo]()

