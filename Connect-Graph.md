---
external help file: autographps-sdk-help.xml
Module Name: autographps-sdk
online version:
schema: 2.0.0
---

# Connect-Graph

## SYNOPSIS
{{ Fill in the Synopsis }}

## SYNTAX

### msgraph (Default)
```
Connect-Graph [[-Permissions] <String[]>] [-AppId <String>] [-NoninteractiveAppOnlyAuth] [-TenantId <String>]
 [-Confidential] [-Cloud <String>] [-AppRedirectUri <Uri>] [-NoBrowserSigninUI] [-AuthProtocol <String>]
 [-UserAgent <String>] [<CommonParameters>]
```

### secret
```
Connect-Graph [[-Permissions] <String[]>] [-AppId <String>] [-NoninteractiveAppOnlyAuth] [-TenantId <String>]
 [-Confidential] [-Secret] -Password <SecureString> [-Cloud <String>] [-AppRedirectUri <Uri>]
 [-NoBrowserSigninUI] [-GraphEndpointUri <Uri>] [-AuthenticationEndpointUri <Uri>] [-GraphResourceUri <Uri>]
 [-AuthProtocol <String>] [-UserAgent <String>] [<CommonParameters>]
```

### autocert
```
Connect-Graph [[-Permissions] <String[]>] [-AppId <String>] [-NoninteractiveAppOnlyAuth] [-TenantId <String>]
 [-Confidential] [-Cloud <String>] [-AppRedirectUri <Uri>] [-NoBrowserSigninUI] [-UserAgent <String>]
 [<CommonParameters>]
```

### certpath
```
Connect-Graph [[-Permissions] <String[]>] [-AppId <String>] [-NoninteractiveAppOnlyAuth] [-TenantId <String>]
 -CertificatePath <String> [-Confidential] [-Cloud <String>] [-AppRedirectUri <Uri>] [-NoBrowserSigninUI]
 [-GraphEndpointUri <Uri>] [-AuthenticationEndpointUri <Uri>] [-GraphResourceUri <Uri>]
 [-AuthProtocol <String>] [-UserAgent <String>] [<CommonParameters>]
```

### cert
```
Connect-Graph [[-Permissions] <String[]>] [-AppId <String>] [-NoninteractiveAppOnlyAuth] [-TenantId <String>]
 -Certificate <X509Certificate2> [-Confidential] [-Cloud <String>] [-AppRedirectUri <Uri>] [-NoBrowserSigninUI]
 [-GraphEndpointUri <Uri>] [-AuthenticationEndpointUri <Uri>] [-GraphResourceUri <Uri>]
 [-AuthProtocol <String>] [-UserAgent <String>] [<CommonParameters>]
```

### customendpoint
```
Connect-Graph [[-Permissions] <String[]>] [-AppId <String>] [-TenantId <String>] [-CertificatePath <String>]
 [-Certificate <X509Certificate2>] [-Confidential] [-Secret] [-Password <SecureString>] [-AppRedirectUri <Uri>]
 [-NoBrowserSigninUI] -GraphEndpointUri <Uri> -AuthenticationEndpointUri <Uri> [-GraphResourceUri <Uri>]
 [-AuthProtocol <String>] [-AADGraph] [-UserAgent <String>] [<CommonParameters>]
```

### cloud
```
Connect-Graph [[-Permissions] <String[]>] [-AppId <String>] [-TenantId <String>] [-Confidential]
 -Cloud <String> [-AppRedirectUri <Uri>] [-NoBrowserSigninUI] [-UserAgent <String>] [<CommonParameters>]
```

### aadgraph
```
Connect-Graph [-TenantId <String>] [-Confidential] [-AppRedirectUri <Uri>] [-NoBrowserSigninUI] [-AADGraph]
 [-UserAgent <String>] [<CommonParameters>]
```

### reconnect
```
Connect-Graph [-TenantId <String>] [-Confidential] [-AppRedirectUri <Uri>] [-NoBrowserSigninUI]
 [-UserAgent <String>] [-Reconnect] [<CommonParameters>]
```

### existingconnection
```
Connect-Graph [-TenantId <String>] [-Confidential] [-AppRedirectUri <Uri>] [-NoBrowserSigninUI]
 [-UserAgent <String>] -Connection <PSObject> [<CommonParameters>]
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

### -AADGraph
{{ Fill AADGraph Description }}

```yaml
Type: SwitchParameter
Parameter Sets: customendpoint
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

```yaml
Type: SwitchParameter
Parameter Sets: aadgraph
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
Parameter Sets: msgraph, secret, autocert, certpath, cert, customendpoint, cloud
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -AppRedirectUri
{{ Fill AppRedirectUri Description }}

```yaml
Type: Uri
Parameter Sets: (All)
Aliases: ReplyUrl

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -AuthProtocol
{{ Fill AuthProtocol Description }}

```yaml
Type: String
Parameter Sets: msgraph, secret, certpath, cert, customendpoint
Aliases:
Accepted values: v1, v2, Default

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -AuthenticationEndpointUri
{{ Fill AuthenticationEndpointUri Description }}

```yaml
Type: Uri
Parameter Sets: secret, certpath, cert
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

```yaml
Type: Uri
Parameter Sets: customendpoint
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Certificate
{{ Fill Certificate Description }}

```yaml
Type: X509Certificate2
Parameter Sets: cert
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

```yaml
Type: X509Certificate2
Parameter Sets: customendpoint
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -CertificatePath
{{ Fill CertificatePath Description }}

```yaml
Type: String
Parameter Sets: certpath
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

```yaml
Type: String
Parameter Sets: customendpoint
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Cloud
{{ Fill Cloud Description }}

```yaml
Type: String
Parameter Sets: msgraph, secret, autocert, certpath, cert
Aliases:
Accepted values: Public, ChinaCloud, GermanyCloud, USGovernmentCloud

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

```yaml
Type: String
Parameter Sets: cloud
Aliases:
Accepted values: Public, ChinaCloud, GermanyCloud, USGovernmentCloud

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
Parameter Sets: (All)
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
Parameter Sets: existingconnection
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -GraphEndpointUri
{{ Fill GraphEndpointUri Description }}

```yaml
Type: Uri
Parameter Sets: secret, certpath, cert
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

```yaml
Type: Uri
Parameter Sets: customendpoint
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -GraphResourceUri
{{ Fill GraphResourceUri Description }}

```yaml
Type: Uri
Parameter Sets: secret, certpath, cert, customendpoint
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -NoBrowserSigninUI
{{ Fill NoBrowserSigninUI Description }}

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

### -NoninteractiveAppOnlyAuth
{{ Fill NoninteractiveAppOnlyAuth Description }}

```yaml
Type: SwitchParameter
Parameter Sets: msgraph, secret, autocert, certpath, cert
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Password
{{ Fill Password Description }}

```yaml
Type: SecureString
Parameter Sets: secret
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

```yaml
Type: SecureString
Parameter Sets: customendpoint
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Permissions
{{ Fill Permissions Description }}

```yaml
Type: String[]
Parameter Sets: msgraph, secret, autocert, certpath, cert, customendpoint, cloud
Aliases:

Required: False
Position: 0
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Reconnect
{{ Fill Reconnect Description }}

```yaml
Type: SwitchParameter
Parameter Sets: reconnect
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Secret
{{ Fill Secret Description }}

```yaml
Type: SwitchParameter
Parameter Sets: secret
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

```yaml
Type: SwitchParameter
Parameter Sets: customendpoint
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -TenantId
{{ Fill TenantId Description }}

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

### -UserAgent
{{ Fill UserAgent Description }}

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
