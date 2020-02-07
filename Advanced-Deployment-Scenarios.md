The ADMU has been developed with large scale deployments in mind. As the tool stands today we are looking to gather customer input on the various environments and use cases, from this we can tweak and improve to the tool to solve a range of scenarios and stream line the account conversion process.

 Powershell Remoting Scenario:

 It is possible to utilize Powershell Remoting to query, report & execute the ADMU tool on multiple systems from a domain controller or member server.

 Report local accounts example
```powershell
$systems = @('10ent17091', '10ent18031', '10ent18091', '10pro17091', '10pro18031', '10pro18091', '81pro')

Invoke-Command -ComputerName $systems {
Get-WmiObject -Class:('Win32_UserProfile') -Property * | Where-Object {$_.Special -eq $false, $_.RoamingConfigured -eq $false} | `
Select-Object Loaded, @{Name = "LastLogin"; EXPRESSION = {$_.ConvertToDateTime($_.lastusetime)}}, @{Name = "UserName"; EXPRESSION = {(New-Object System.Security.Principal.SecurityIdentifier($_.SID)).Translate([System.Security.Principal.NTAccount]).Value}; } |FT
}
```

 Run local file with params example
```powershell
$remotesystem = "10ent17091"
Invoke-Command -ComputerName $remotesystem {
c:\ADMU\powershell\Migration.ps1 -DomainUserName 'tom.hanks' -JumpCloudUserName 'thanks' -TempPassword 'Temp123!' -JumpCloudConnectKey 'CONNECTKEY' -AcceptEULA $true -InstallJCAgent $true -LeaveDomain $true -ForceReboot $true
}
```