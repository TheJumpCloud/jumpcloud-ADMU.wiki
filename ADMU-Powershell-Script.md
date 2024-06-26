The ADMU may be invoked through a PowerShell session. The [Latest versions of the ADMU](https://www.powershellgallery.com/packages/JumpCloud.ADMU) are uploaded to the PowerShell Gallery after each release is published.

### Install the JumpCloud ADMU from the PowerShell Gallery

The ADMU can be installed as a module with the `Install-Module` command in PowerShell. The following example parameter set will migrate domain user `JCADB2\bobfay` to a local user `bob.fay`, install the JumpCloud Agent, Bind the JumpCloud User `bob.fay` to the system. leave the domain and finally reboot.

```powershell
Install-Module -Name JumpCloud.ADMU
Start-Migration -SelectedUserName 'JCADB2\bobfay' -JumpCloudUserName 'bob.fay' -TempPassword 'Temp123!Temp123!' -LeaveDomain $true -ForceReboot $true -InstallJCAgent $true -JumpCloudConnectKey 'ConnectKEY' -AutobindJCUser $true -JumpCloudAPIKey 'APIKEY'
```

### Import Manually

You can also manually download the [JCADMU Release](https://github.com/TheJumpCloud/jumpcloud-ADMU/releases) and load the Start-Migration.ps1 file into the local PowerShell session, then run the 'Start-Migration' command in the session like the example below on systems without PowershellGet. The following example parameter set will migrate domain user `JCADB2\bobfay` to a local user `bob.fay`, install the JumpCloud Agent, Bind the JumpCloud User `bob.fay` to the system. leave the domain and finally reboot.

```powershell
. "\pathTo\jumpcloud-ADMU\jumpcloud-ADMU\Powershell\Start-Migration.ps1"
Start-Migration -SelectedUserName 'JCADB2\bobfay' -JumpCloudUserName 'bob.fay' -TempPassword 'Temp123!Temp123!' -LeaveDomain $true -ForceReboot $true -InstallJCAgent $true -JumpCloudConnectKey 'ConnectKEY' -AutobindJCUser $true -JumpCloudAPIKey 'APIKEY'
```
