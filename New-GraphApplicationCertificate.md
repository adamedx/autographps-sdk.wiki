---
external help file: autographps-sdk-help.xml
Module Name: autographps-sdk
online version:
schema: 2.0.0
---

# New-GraphApplicationCertificate

## SYNOPSIS
{{ Fill in the Synopsis }}

## SYNTAX

### appId
```
New-GraphApplicationCertificate [-AppId] <Guid> [-CertValidityTimeSpan <TimeSpan>]
 [-CertValidityStart <DateTime>] [-CertStoreLocation <Object>] [-Connection <PSObject>] [-Version <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

### objectId
```
New-GraphApplicationCertificate [-CertValidityTimeSpan <TimeSpan>] [-CertValidityStart <DateTime>]
 -ObjectId <Guid> [-CertStoreLocation <Object>] [-Connection <PSObject>] [-Version <String>] [-WhatIf]
 [-Confirm] [<CommonParameters>]
```

### app
```
New-GraphApplicationCertificate [-CertValidityTimeSpan <TimeSpan>] [-CertValidityStart <DateTime>]
 -Application <Object> [-CertStoreLocation <Object>] [-Connection <PSObject>] [-Version <String>] [-WhatIf]
 [-Confirm] [<CommonParameters>]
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

### -AppId
{{ Fill AppId Description }}

```yaml
Type: Guid
Parameter Sets: appId
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Application
{{ Fill Application Description }}

```yaml
Type: Object
Parameter Sets: app
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -CertStoreLocation
{{ Fill CertStoreLocation Description }}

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

### -CertValidityStart
{{ Fill CertValidityStart Description }}

```yaml
Type: DateTime
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -CertValidityTimeSpan
{{ Fill CertValidityTimeSpan Description }}

```yaml
Type: TimeSpan
Parameter Sets: (All)
Aliases:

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

### -ObjectId
{{ Fill ObjectId Description }}

```yaml
Type: Guid
Parameter Sets: objectId
Aliases:

Required: True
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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### None

## OUTPUTS

### System.Object
## NOTES

## RELATED LINKS
