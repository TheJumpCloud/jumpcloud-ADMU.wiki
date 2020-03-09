The ADMU PowerShell script can migrate users by passing in parameters through the PowerShell CLI. 

**To run the ADMU from PowerShell, first load functions.ps1 then run the 'Start-Migration' command in the session like the example below:**

![ps-function-start-migration](images/ps_functions_start-migration.png)

Example migration of jsmith user:

```powershell
Start-Migration -DomainUserName 'jsmith' -JumpCloudUserName 'john.smith' -TempPassword 'Temp123!' -JumpCloudConnectKey 'CONNECTKEYHERE' -AcceptEULA $true -InstallJCAgent $true -LeaveDomain $true -ForceReboot $true -AZureADProfile $false
```

 If the parameters -AcceptEULA -InstallJCAgent -LeaveDomain or -ForceReboot are not added, they will default to $false.

 The PowerShell script validates the main parameters (DomainUserName, JumpCloudUserName, TempPassword and JumpCloudConnectKey) and requires that those parameters contain values. The -JumpCloudConnectKey parameter must be 40 characters.

![powershell-wrong-connect-key](images/ps_wrong_connect_key.PNG)

Currently, if a non-existing domain username is passed through the ADMU PowerShell script, the program will continue and error at the 'user group addition' step in the script. Earlier validation of user account existence both locally and on the domain will be added into a future version of the tool.

![image11](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_11.png)

The image below shows the script returning an error at the 'user group addition' step.

![image12](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_12.png)
