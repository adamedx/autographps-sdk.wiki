---
external help file: autographps-sdk-help.xml
Module Name: autographps-sdk
online version:
schema: 2.0.0
---

# Remove-GraphApplicationConsent

## SYNOPSIS
{{ Fill in the Synopsis }}

## SYNTAX

### delegated (Default)
```
Remove-GraphApplicationConsent [-AppId] <Guid[]> -DelegatedUserPermissions <String[]> [-Principal <Object>]
 [-Connection <Object>] [-Version <Object>] [<CommonParameters>]
```

### allpermissions
```
Remove-GraphApplicationConsent [-AppId] <Guid[]> [-AllPermissions] [-Connection <Object>] [-Version <Object>]
 [<CommonParameters>]
```

### delegatedallusers
```
Remove-GraphApplicationConsent [-AppId] <Guid[]> -DelegatedUserPermissions <String[]> [-ConsentForAllUsers]
 [-Connection <Object>] [-Version <Object>] [<CommonParameters>]
```

### application
```
Remove-GraphApplicationConsent [-AppId] <Guid[]> -ApplicationPermissions <String[]> [-Connection <Object>]
 [-Version <Object>] [<CommonParameters>]
```

### consentgrant
```
Remove-GraphApplicationConsent -ConsentGrant <Object> [-Connection <Object>] [-Version <Object>]
 [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### Example 1
```powershell
PS C:\> {{ Add example code here }}
```

{{ Add example description here }}

## PARAMETERS

### -AllPermissions
{{ Fill AllPermissions Description }}

```yaml
Type: SwitchParameter
Parameter Sets: allpermissions
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -AppId
{{ Fill AppId Description }}

```yaml
Type: Guid[]
Parameter Sets: delegated, allpermissions, delegatedallusers, application
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ApplicationPermissions
{{ Fill ApplicationPermissions Description }}

```yaml
Type: String[]
Parameter Sets: application
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Connection
{{ Fill Connection Description }}

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ConsentForAllUsers
{{ Fill ConsentForAllUsers Description }}

```yaml
Type: SwitchParameter
Parameter Sets: delegatedallusers
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ConsentGrant
{{ Fill ConsentGrant Description }}

```yaml
Type: Object
Parameter Sets: consentgrant
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -DelegatedUserPermissions
{{ Fill DelegatedUserPermissions Description }}

```yaml
Type: String[]
Parameter Sets: delegated, delegatedallusers
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Principal
{{ Fill Principal Description }}

```yaml
Type: Object
Parameter Sets: delegated
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Version
{{ Fill Version Description }}

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### System.Object

## OUTPUTS

### System.Object
## NOTES

## RELATED LINKS
