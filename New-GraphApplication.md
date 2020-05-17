---
external help file: autographps-sdk-help.xml
Module Name: autographps-sdk
online version:
schema: 2.0.0
---

# New-GraphApplication

## SYNOPSIS
{{ Fill in the Synopsis }}

## SYNTAX

### publicapp (Default)
```
New-GraphApplication [-Name] <String> [-RedirectUris <String[]>] [-InfoUrl <Uri>] [-Tags <String[]>]
 [-Tenancy <AppTenancy>] [-DelegatedUserPermissions <String[]>] [-AADAccountsOnly] [-ConsentForAllUsers]
 [-NoConsent] [-SkipTenantRegistration] [-SkipPermissionNameCheck] [-UserIdToConsent <String>]
 [-Version <String>] [-Connection <PSObject>] [<CommonParameters>]
```

### confidentialapp
```
New-GraphApplication [-Name] <String> [-RedirectUris <String[]>] [-InfoUrl <Uri>] [-Tags <String[]>]
 [-Tenancy <AppTenancy>] -ApplicationPermissions <String[]> [-Confidential] [-NoCredential]
 [-ConsentForAllUsers] [-NoConsent] [-SkipTenantRegistration] [-SkipPermissionNameCheck]
 [-UserIdToConsent <String>] [-Version <String>] [-Connection <PSObject>] [<CommonParameters>]
```

### confidentialappexistingcert
```
New-GraphApplication [-Name] <String> [-RedirectUris <String[]>] [-InfoUrl <Uri>] [-Tags <String[]>]
 [-Tenancy <AppTenancy>] [-Confidential] [-NoCredential] [-ConsentForAllUsers] [-NoConsent]
 [-SkipTenantRegistration] [-SkipPermissionNameCheck] -Certificate <Object> [-UserIdToConsent <String>]
 [-Version <String>] [-Connection <PSObject>] [<CommonParameters>]
```

### confidentialappnewcert
```
New-GraphApplication [-Name] <String> [-RedirectUris <String[]>] [-InfoUrl <Uri>] [-Tags <String[]>]
 [-Tenancy <AppTenancy>] [-Confidential] [-NoCredential] [-ConsentForAllUsers] [-NoConsent]
 [-SkipTenantRegistration] [-SkipPermissionNameCheck] [-CertStoreLocation <Object>]
 [-CertValidityTimeSpan <TimeSpan>] [-CertValidityStart <DateTime>] [-CertOutputDirectory <String>]
 [-UserIdToConsent <String>] [-Version <String>] [-Connection <PSObject>] [<CommonParameters>]
```

### confidentialappexistingcertpath
```
New-GraphApplication [-Name] <String> [-RedirectUris <String[]>] [-InfoUrl <Uri>] [-Tags <String[]>]
 [-Tenancy <AppTenancy>] [-Confidential] [-NoCredential] [-ConsentForAllUsers] [-NoConsent]
 [-SkipTenantRegistration] [-SkipPermissionNameCheck] -ExistingCertStorePath <Object>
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

### -AADAccountsOnly
{{ Fill AADAccountsOnly Description }}

```yaml
Type: SwitchParameter
Parameter Sets: publicapp
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ApplicationPermissions
{{ Fill ApplicationPermissions Description }}

```yaml
Type: String[]
Parameter Sets: confidentialapp
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -CertOutputDirectory
{{ Fill CertOutputDirectory Description }}

```yaml
Type: String
Parameter Sets: confidentialappnewcert
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -CertStoreLocation
{{ Fill CertStoreLocation Description }}

```yaml
Type: Object
Parameter Sets: confidentialappnewcert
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
Parameter Sets: confidentialappnewcert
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
Parameter Sets: confidentialappnewcert
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Certificate
{{ Fill Certificate Description }}

```yaml
Type: Object
Parameter Sets: confidentialappexistingcert
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Confidential
{{ Fill Confidential Description }}

```yaml
Type: SwitchParameter
Parameter Sets: confidentialapp, confidentialappexistingcert, confidentialappnewcert, confidentialappexistingcertpath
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
Type: PSObject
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
Parameter Sets: publicapp
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ExistingCertStorePath
{{ Fill ExistingCertStorePath Description }}

```yaml
Type: Object
Parameter Sets: confidentialappexistingcertpath
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -InfoUrl
{{ Fill InfoUrl Description }}

```yaml
Type: Uri
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Name
{{ Fill Name Description }}

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -NoConsent
{{ Fill NoConsent Description }}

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

### -NoCredential
{{ Fill NoCredential Description }}

```yaml
Type: SwitchParameter
Parameter Sets: confidentialapp, confidentialappexistingcert, confidentialappnewcert, confidentialappexistingcertpath
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -RedirectUris
{{ Fill RedirectUris Description }}

```yaml
Type: String[]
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
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -SkipTenantRegistration
{{ Fill SkipTenantRegistration Description }}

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

### -Tags
{{ Fill Tags Description }}

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Tenancy
{{ Fill Tenancy Description }}

```yaml
Type: AppTenancy
Parameter Sets: (All)
Aliases:
Accepted values: Auto, SingleTenant, AnyTenant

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
