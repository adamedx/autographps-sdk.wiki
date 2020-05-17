---
external help file: autographps-sdk-help.xml
Module Name: autographps-sdk
online version:
schema: 2.0.0
---

# Get-GraphApplication

## SYNOPSIS
{{ Fill in the Synopsis }}

## SYNTAX

### appid (Default)
```
Get-GraphApplication [[-AppId] <Object>] [-RawContent] [-Version <String>] [<CommonParameters>]
```

### objectid
```
Get-GraphApplication -ObjectId <Object> [-RawContent] [-Version <String>] [<CommonParameters>]
```

### odatafilter
```
Get-GraphApplication -Filter <Object> [-RawContent] [-Version <String>] [<CommonParameters>]
```

### name
```
Get-GraphApplication -Name <Object> [-RawContent] [-Version <String>] [<CommonParameters>]
```

### ExistingConnectionName
```
Get-GraphApplication [-RawContent] [-Version <String>] [-Connection <PSObject>] [<CommonParameters>]
```

### ExistingConnectionObjectId
```
Get-GraphApplication [-RawContent] [-Version <String>] [-Connection <PSObject>] [<CommonParameters>]
```

### ExistingConnectionODataFilter
```
Get-GraphApplication [-RawContent] [-Version <String>] [-Connection <PSObject>] [<CommonParameters>]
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
Type: Object
Parameter Sets: appid
Aliases:

Required: False
Position: 0
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Connection
{{ Fill Connection Description }}

```yaml
Type: PSObject
Parameter Sets: ExistingConnectionName, ExistingConnectionObjectId, ExistingConnectionODataFilter
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Filter
{{ Fill Filter Description }}

```yaml
Type: Object
Parameter Sets: odatafilter
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Name
{{ Fill Name Description }}

```yaml
Type: Object
Parameter Sets: name
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ObjectId
{{ Fill ObjectId Description }}

```yaml
Type: Object
Parameter Sets: objectid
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

### None

## OUTPUTS

### System.Object
## NOTES

## RELATED LINKS
