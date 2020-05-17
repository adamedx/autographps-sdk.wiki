---
external help file: autographps-sdk-help.xml
Module Name: autographps-sdk
online version:
schema: 2.0.0
---

# Remove-GraphItem

## SYNOPSIS
Deletes resources such as users, groups, drive items, or any other resource from the Graph.

## SYNTAX

### FromObjectsExistingConnection
```
Remove-GraphItem [[-Uri] <Uri>] -TargetItem <Object> [-Filter <String>] [-Version <String>] [-AbsoluteUri]
 [-Headers <Hashtable>] -Connection <PSObject> [-WhatIf] [-Confirm] [<CommonParameters>]
```

### FromObjects
```
Remove-GraphItem [[-Uri] <Uri>] -TargetItem <Object> [-Filter <String>] [-Version <String>] [-AbsoluteUri]
 [-Headers <Hashtable>] [-Permissions <String[]>] [-Cloud <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### FromUri
```
Remove-GraphItem [[-Uri] <Uri>] [-Filter <String>] [-Version <String>] [-AbsoluteUri] [-Headers <Hashtable>]
 [-Permissions <String[]>] [-Cloud <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### FromUriExistingConnection
```
Remove-GraphItem [[-Uri] <Uri>] [-Filter <String>] [-Version <String>] [-AbsoluteUri] [-Headers <Hashtable>]
 -Connection <PSObject> [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
The Remove-GraphItem command issues a DELETE request against the URI for one or more Graph objects; if successful, any such objects will be deleted from the Graph according to Graph REST API semantics.

## EXAMPLES

### EXAMPLE 1
```
Remove-GraphItem groups/19f1afdc-376c-48b7-9125-54ac8e73e3a3
```

Confirm
Are you sure you want to perform this action?
Performing the operation "DELETE" on target "groups/19f1afdc-376c-48b7-9125-54ac8e73e3a3".
\[Y\] Yes  \[A\] Yes to All  \[N\] No  \[L\] No to All  \[S\] Suspend  \[?\] Help (default is "Y"):Y

This example removes the group object with ID 19f1afdc-376c-48b7-9125-54ac8e73e3a3; it ultimately makes a DELETE request against the URI https://graph.microsoft.com/v1.0/groups/19f1afdc-376c-48b7-9125-54ac8e73e3a3.
By default, the command asks for confirmation, so a prompt was displayed that requires the user to enter "A" or "Y" to proceed.

### EXAMPLE 2
```
Get-GraphResource user/26a733c2-e87f-4030-a128-a8968c6ee204 | Remove-GraphItem -Confirm:$false
```

This example pipes the output of Get-GraphResource for a user object to Remove-GraphItem.
This results in the deletion of that user object.
Because the Confirm option was specified with the value '$false", no confirmation prompt was displayed and the command proceeded to delete the target without further user interaction.

Get-GraphResource
Invoke-GraphRequest
New-GraphConnection
Connect-Graph

## PARAMETERS

### -Uri
If this parameter is specified and the TargetItem parameter is not specified, this Uri specifies a URI relative to the current Graph's API version.
For example, if the current Graph endpoint is https://graph.microsoft.com and the API version is v1.0, a Uri parameter of 'users/user1@domain.org' specifies that this command must delete the object at https://graph.microsoft.com/v1.0/users/user1@domain.org.
Note that the version may be overridden by the Version parameter (see the documentation for Version below).
If the AbsoluteUri parameter is specified, the Uri parameter must be an absolute Uri (see the AbsoluteUri documentation below).
If TargetItem is specified, the Uri parameter is interpreted as the "parent" of the objects to delete -- see the documentation for the TargetItem parameter.

```yaml
Type: Uri
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -TargetItem
TargetItem may be any object returned by Get-GraphResource or Invoke-GraphRequest.
Remove-GraphItem will attempt to delete that object from the Graph.
If both Uri and TargetItem are specified, the Uri and TargetItem parameters are intepreted together as the path of the item to delete, i.e.
for each specified TargetItem, a relative URI consisting of the Uri parameter succeeded with a segment named with the TargetItem object's id property.
The TargetItem parameter accepts one or more objects from the pipeline as objects to delete.

```yaml
Type: Object
Parameter Sets: FromObjectsExistingConnection, FromObjects
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -Filter
Specifies a filter using the OData specification to filter the items to be deleted from the Uri or TargetItem that is specified.
This parameter may not be supported by all Graph Uris.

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

### -Version
Specifies the Graph API version that this command should target when making Graph requests.
When not specified, the API version of the current Graph is used, which is v1.0 for the default Graph.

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

### -AbsoluteUri
By default the URIs specified by the Uri or TargetItem parameters are relative to the current Graph endpoint and API version (or the version specified by the Version parameter).
If the AbsoluteUri parameter is specified, such URIs must be given as absolute URIs starting with the schema, e.g.
instead of a URI such as 'me/messages', the Uri or TargetItem parameters must be https://graph.microsoft.com/v1.0/me/messages when the current Graph endpoint is graph.microsoft.com and the version is v1.0.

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

### -Headers
Specifies optional HTTP headers to include in the request to Graph, which some parts of the Graph API may support.
The headers must be specified as a HashTable, where each key in the hash table is the name of the header, and the value for that key is the value of the header.

```yaml
Type: Hashtable
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Permissions
Specifies that for this command invocation, an access token with the specified delegated permissions must be acquired and then used to make the call.
This will result in a sign-in UX.
This is useful when the permissions for the current Graph's Connection are not sufficient for the command to succeed.
For more information on permissions, see documentation at https://developer.microsoft.com/en-us/graph/docs/concepts/permissions_reference.
When this permission is not specified (default), the current Graph's existing access token is used for requests, and if no such token exists, the Graph's existng Connection object is used to acquire one.

```yaml
Type: String[]
Parameter Sets: FromObjects, FromUri
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Cloud
Specifies that for this command invocation, an access token with delegated permissions for the specified cloud must be acquired and then used to make the call.
This will result in a sign-in UX.

```yaml
Type: String
Parameter Sets: FromObjects, FromUri
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Connection
Specifies a Connection object returned by the New-GraphConnection command whose Graph endpoint will be accessed when making Graph requests with this command.

```yaml
Type: PSObject
Parameter Sets: FromObjectsExistingConnection, FromUriExistingConnection
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -WhatIf
Shows what would happen if the cmdlet runs.
The cmdlet is not run.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: wi

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Confirm
Prompts you for confirmation before running the cmdlet.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: cf

Required: False
Position: Named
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
