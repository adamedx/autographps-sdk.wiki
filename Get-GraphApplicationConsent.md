---
external help file: autographps-sdk-help.xml
Module Name: autographps-sdk
online version:
schema: 2.0.0
---

# Get-GraphApplicationConsent

## SYNOPSIS
{{ Fill in the Synopsis }}

## SYNTAX

### TenantOrSpecificPrincipal (Default)
```
Get-GraphApplicationConsent [-AppId] <Guid[]> [-RawContent] [<CommonParameters>]
```

### TenantOrSpecificPrinicpal
```
Get-GraphApplicationConsent [-AppId] <Guid[]> [-Tenant] [-RawContent] [-Principal <Object>]
 [<CommonParameters>]
```

### entiretenant
```
Get-GraphApplicationConsent [-AppId] <Guid[]> [-Tenant] [-RawContent] [<CommonParameters>]
```

### specificprincipal
```
Get-GraphApplicationConsent [-AppId] <Guid[]> [-RawContent] -Principal <Object> [<CommonParameters>]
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
Type: Guid[]
Parameter Sets: (All)
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Principal
{{ Fill Principal Description }}

```yaml
Type: Object
Parameter Sets: TenantOrSpecificPrinicpal
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

```yaml
Type: Object
Parameter Sets: specificprincipal
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -RawContent
{{ Fill RawContent Description }}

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

### -Tenant
{{ Fill Tenant Description }}

```yaml
Type: SwitchParameter
Parameter Sets: TenantOrSpecificPrinicpal
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

```yaml
Type: SwitchParameter
Parameter Sets: entiretenant
Aliases:

Required: True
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
