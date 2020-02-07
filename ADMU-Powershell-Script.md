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
