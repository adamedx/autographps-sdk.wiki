---
external help file: autographps-sdk-help.xml
Module Name: autographps-sdk
online version:
schema: 2.0.0
---

# Remove-GraphApplicationCertificate

## SYNOPSIS
{{ Fill in the Synopsis }}

## SYNTAX

### AllCertificatesExistingConnection
```
Remove-GraphApplicationCertificate [-AppId] <Guid> [-AllCertificates] [-Version <String>]
 [-Connection <PSObject>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### FromThumbprintExistingConnection
```
Remove-GraphApplicationCertificate [-AppId] <Guid> -Thumbprint <Object> [-Version <String>]
 -Connection <PSObject> [-WhatIf] [-Confirm] [<CommonParameters>]
```

### FromThumbprint
```
Remove-GraphApplicationCertificate [-AppId] <Guid> -Thumbprint <Object> [-Version <String>] [-WhatIf]
 [-Confirm] [<CommonParameters>]
```

### FromUniqueIdExistingConnection
```
Remove-GraphApplicationCertificate [-AppId] <Guid> [-KeyId] <Guid> [-Version <String>] -Connection <PSObject>
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

### FromUniqueId
```
Remove-GraphApplicationCertificate [-AppId] <Guid> [-KeyId] <Guid> [-Version <String>] [-WhatIf] [-Confirm]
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

### -AllCertificates
{{ Fill AllCertificates Description }}

```yaml
Type: SwitchParameter
Parameter Sets: AllCertificatesExistingConnection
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
Type: Guid
Parameter Sets: AllCertificatesExistingConnection, FromThumbprintExistingConnection, FromThumbprint
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

```yaml
Type: Guid
Parameter Sets: FromUniqueIdExistingConnection, FromUniqueId
Aliases:

Required: True
Position: 0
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
Parameter Sets: AllCertificatesExistingConnection
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

```yaml
Type: PSObject
Parameter Sets: FromThumbprintExistingConnection, FromUniqueIdExistingConnection
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -KeyId
{{ Fill KeyId Description }}

```yaml
Type: Guid
Parameter Sets: FromUniqueIdExistingConnection, FromUniqueId
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Thumbprint
{{ Fill Thumbprint Description }}

```yaml
Type: Object
Parameter Sets: FromThumbprintExistingConnection, FromThumbprint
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

### System.Guid

## OUTPUTS

### System.Object
## NOTES

## RELATED LINKS
