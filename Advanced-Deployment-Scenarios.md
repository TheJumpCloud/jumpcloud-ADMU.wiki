The ADMU has been developed with large scale deployments in mind. Organizations with multiple domain-bound systems should be able to mass migrate systems using ADMU. 

The scripts and process is in development and subject to change and improvements, it is currently provided to show potential use cases with the tool.

Check out the following sections
  * [PS Remoting](powershell-remoting)
  * [Deploy Scripts](deploy-scripts)
  * [Invoke-Command](invoke-command)
https://github.com/TheJumpCloud/jumpcloud-ADMU/wiki/powershell-remoting

Report local accounts example:
-----------------------------
```powershell
$systems = @('10ent17091', '10ent18031', '10ent18091', '10pro17091', '10pro18031', '10pro18091', '81pro')

Invoke-Command -ComputerName $systems {
Get-WmiObject -Class:('Win32_UserProfile') -Property * | Where-Object {$_.Special -eq $false, $_.RoamingConfigured -eq $false} | `
Select-Object Loaded, @{Name = "LastLogin"; EXPRESSION = {$_.ConvertToDateTime($_.lastusetime)}}, @{Name = "UserName"; EXPRESSION = {(New-Object System.Security.Principal.SecurityIdentifier($_.SID)).Translate([System.Security.Principal.NTAccount]).Value}; } |FT
}
```
