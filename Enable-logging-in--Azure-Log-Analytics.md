Some of the internal PowerShell Scripts are able to create Log-Entries in Azure Log Analytics.

# Requirements
* Azure Log Analytics Workspace (Free is able to hold Log-Entries for 7 Days)

# Activate Log-Analytics
## Installation
Install the "WriteAnalyticsLog" PowerShell Module from the PowerShell gallery on every client:
```
Install-Module -Name WriteAnalyticsLog -Force
```

## Configuration
To store your connection information on the client use "Set-LogAnalytics" Cmdlet to enter your WorkspaceId and SharedKey:
```
Set-LogAnalytics -WorkspaceID <string> -SharedKey <string> -LogType <string>
```
> Note: You have to run the Set-LogAnalytics command with your details on every client

## Verify
Each Client will encrypt the connection information and store it in registry:
```
[HKEY_LOCAL_MACHINE\SOFTWARE\itnetx\WriteAnalyticsLogs]
"ConnectionString"="<encrypted data>"
```

## Write a Log-Entry
If you want to store a custom Log-Entry you can use the command:
```
Write-Log -JSON <Object> [-LogType <string>]
```
Example:
```
Write-Log -JSON ([pscustomobject]@{Computer = $env:COMPUTERNAME; EventID = 9999}) -LogType "DevCDRCore"
```

> Note: it may take a moment until you can query the data in Azure Log Analytics
