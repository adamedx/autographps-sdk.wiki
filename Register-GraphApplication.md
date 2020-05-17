---
external help file: autographps-sdk-help.xml
Module Name: autographps-sdk
online version:
schema: 2.0.0
---

# Register-GraphApplication

## SYNOPSIS
{{ Fill in the Synopsis }}

## SYNTAX

### simple (Default)
```
Register-GraphApplication [-AppId] <String> [-ImportFromOtherTenant] [-Version <String>]
 [-Connection <PSObject>] [<CommonParameters>]
```

### consentall
```
Register-GraphApplication [-AppId] <String> [-ImportFromOtherTenant] [-AllPermissions] [-ConsentAllUsers]
 [-UserIdToConsent <String>] [-Version <String>] [-Connection <PSObject>] [<CommonParameters>]
```

### explicitscopes
```
Register-GraphApplication [-AppId] <String> [-DelegatedUserPermissions <String[]>]
 [-ApplicationPermissions <String[]>] [-SkipPermissionNameCheck] [-ImportFromOtherTenant] [-ConsentAllUsers]
 [-UserIdToConsent <String>] [-Version <String>] [-Connection <PSObject>] [<CommonParameters>]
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
Parameter Sets: consentall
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
Type: String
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
Type: PSObject
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ConsentAllUsers
{{ Fill ConsentAllUsers Description }}

```yaml
Type: SwitchParameter
Parameter Sets: consentall, explicitscopes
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

### -ImportFromOtherTenant
{{ Fill ImportFromOtherTenant Description }}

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

### -SkipPermissionNameCheck
{{ Fill SkipPermissionNameCheck Description }}

```yaml
Type: SwitchParameter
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
Type: String
Parameter Sets: consentall, explicitscopes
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
Type: String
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

### System.String

## OUTPUTS

### System.Object
## NOTES

## RELATED LINKS
