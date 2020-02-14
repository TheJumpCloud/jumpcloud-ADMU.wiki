The ADMU has been developed with large scale deployments in mind. Organizations with multiple domain-bound systems should be able to mass migrate systems using ADMU. 

Further scripts will be added in the near future to help utilize active directory and its processes to deploy, execute and manage the conversion of large scale deployments.

**PowerShell Remoting Example:**

The ADMU powershell scripts must first be distributed to the remote systems, then powershell remoting could be utilized to query local accounts and run the migration script.

Report local accounts example:
-----------------------------
```powershell
$systems = @('10ent17091', '10ent18031', '10ent18091', '10pro17091', '10pro18031', '10pro18091', '81pro')

Invoke-Command -ComputerName $systems {
Get-WmiObject -Class:('Win32_UserProfile') -Property * | Where-Object {$_.Special -eq $false, $_.RoamingConfigured -eq $false} | `
Select-Object Loaded, @{Name = "LastLogin"; EXPRESSION = {$_.ConvertToDateTime($_.lastusetime)}}, @{Name = "UserName"; EXPRESSION = {(New-Object System.Security.Principal.SecurityIdentifier($_.SID)).Translate([System.Security.Principal.NTAccount]).Value}; } |FT
}
```

Run local file with parameters example:
-----------------------------
```powershell
$remotesystem = "10ent17091"
Invoke-Command -ComputerName $remotesystem {
c:\ADMU\Functions.ps1; start-migration -DomainUserName 'tom.hanks' -JumpCloudUserName 'thanks' -TempPassword 'Temp123!' -JumpCloudConnectKey 'CONNECTKEY' -AcceptEULA $true -InstallJCAgent $true -LeaveDomain $true -ForceReboot $true
}
```
