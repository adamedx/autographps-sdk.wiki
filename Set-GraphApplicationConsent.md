---
external help file: autographps-sdk-help.xml
Module Name: autographps-sdk
online version:
schema: 2.0.0
---

# Set-GraphApplicationConsent

## SYNOPSIS
{{ Fill in the Synopsis }}

## SYNTAX

### simple (Default)
```
Set-GraphApplicationConsent [-AppId] <Guid[]> [-ConsentForAllUsers] [-UserIdToConsent <Object>]
 [-Connection <Object>] [-Version <Object>] [<CommonParameters>]
```

### allconfiguredpermissions
```
Set-GraphApplicationConsent [-AppId] <Guid[]> [-AllPermissions] [-ConsentForAllUsers]
 [-UserIdToConsent <Object>] [-Connection <Object>] [-Version <Object>] [<CommonParameters>]
```

### explicitscopes
```
Set-GraphApplicationConsent [-AppId] <Guid[]> [-DelegatedUserPermissions <String[]>]
 [-ApplicationPermissions <String[]>] [-ConsentForAllUsers] [-UserIdToConsent <Object>] [-Connection <Object>]
 [-Version <Object>] [<CommonParameters>]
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
Parameter Sets: allconfiguredpermissions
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
Parameter Sets: (All)
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ApplicationPermissions
{{ Fill ApplicationPermissions Description }}

```yaml
Type: String[]
Parameter Sets: explicitscopes
Aliases:

Required: False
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
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -DelegatedUserPermissions
{{ Fill DelegatedUserPermissions Description }}

```yaml
Type: String[]
Parameter Sets: explicitscopes
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -UserIdToConsent
{{ Fill UserIdToConsent Description }}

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

### System.Guid[]

## OUTPUTS

### System.Object
## NOTES

## RELATED LINKS
