The powershell script Migration.ps1 requires Functions.ps1 to be present in the same directory as it relies on importing functions from the Functions.ps1 file to work.

![image8](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_8.png)


![image9](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_9.png)


```powershell
.\Migration.ps1 -DomainUserName 'tcruise' -JumpCloudUserName 'tom.cruise' -TempPassword 'Temp123!' -JumpCloudConnectKey '4e7699c4c1c1e3126fb627240723cb3g292ebc75' -AcceptEULA $true -InstallJCAgent $true -LeaveDomain $true -ForceReboot $true
```


 If the paramaters -AcceptEULA -InstallJCAgent -LeaveDomain  or -ForceReboot are not added to the command they will default to $false.


 The Powershell script has validation on the main parameters and requires them to not to be empty as well as the -jumpcloudconnectkey must be 40chars or it will not move forward.

![image10](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_10.png)


 Currently if you pass in a domain username that doesn’t exist it will continue and error at the 'user group addition' step in the script. Earlier Validation of this user accounts existence both locally and on the domain will be added into a future version of the tool to better gate and only allow conversions of possible accounts. This is controlled by the GUI implementation and its use of the selection list.

![image11](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_11.png)

![image12](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_12.png)

## Advanced Deployment Scenarios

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