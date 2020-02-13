It is possible to call the powershell script directly passing in parameters. For this it is required to run the functions.ps1 and then run the 'Start-Migration' command in the session.

_**IMG - PS_functions_start-migration**_

![image8](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_8.png)

![image9](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_9.png)

```powershell
.\Migration.ps1 -DomainUserName 'tcruise' -JumpCloudUserName 'tom.cruise' -TempPassword 'Temp123!' -JumpCloudConnectKey '4e7699c4c1c1e3126fb627240723cb3g292ebc75' -AcceptEULA $true -InstallJCAgent $true -LeaveDomain $true -ForceReboot $true
```

 If the parameters -AcceptEULA -InstallJCAgent -LeaveDomain or -ForceReboot are not added, they will default to $false.

 The PowerShell script validates the main parameters (DomainUserName, JumpCloudUserName, TempPassword and JumpCloudConnectKey) and requires that those parameters contain values. The -JumpCloudConnectKey parameter must be 40 characters.

_**IMG - PS_wrong_connect_key**_

![image10](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_10.png)

Currently, if a non-existing domain username is passed through the ADMU PowerShell script, the program will continue and error at the 'user group addition' step in the script. Earlier validation of user account existence both locally and on the domain will be added into a future version of the tool.

![image11](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_11.png)

The image below shows the script returning an error at the 'user group addition' step.

![image12](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_12.png)
