The ADMU PowerShell script can migrate users by passing in parameters through the PowerShell CLI.

**Option 1: Install the JumpCloud ADMU from the powershell gallery:**

https://www.powershellgallery.com/packages/JumpCloud.ADMU

![ps-function-start-migration](images/ps_functions_start-migration2.png)

**Option 2: You can also manually download the [JCADMU Release](https://github.com/TheJumpCloud/jumpcloud-ADMU/releases) and load the Start-Migration.ps1 file into the local powershell session, then run the 'Start-Migration' command in the session like the example below on systems without PowershellGet:**

![ps-function-start-migration](images/ps_functions_start-migration.png)

_**Example migration of jsmith user:**_

```powershell
Start-Migration -DomainUserName 'jsmith' -JumpCloudUserName 'john.smith' -TempPassword 'Temp123!' -JumpCloudConnectKey 'CONNECTKEYHERE' -AcceptEULA $true -InstallJCAgent $true -LeaveDomain $true -ForceReboot $true -AZureADProfile $false
```

If the parameters `-AcceptEULA` `-InstallJCAgent` `-LeaveDomain` `-ForceReboot` `–AzureADProfile` or `-Customxml` are not added, they will default to $false.

The PowerShell script validates the main parameters `-DomainUserName` `-JumpCloudUserName` `-TempPassword` and `-JumpCloudConnectKey` and requires that these parameters be populated. 

`-DomainUserName` is validated to make sure it exists on the system.

![powershell-userprofiles1](images/ps_userprofiles_1.png)

Only the domain username JCADB2\bob.lazar exists on this system and as a result if we try to pass in `-DomainUserName` ‘blazar2’ it will error.

![powershell-domainuserexists](images/ps_domain_user_exists.png)

`-JumpCloudUserName` is validated to make sure the local username is unique and not already in use. If it is already in use you would see the following error.

![powershell-jumpcloudusernameinuse](images/ps_jumpcloudusernameinuse.png)

If `-InstallJCAgent $true` the Jumpcloud agent will be installed and the `-JumpCloudConnectKey` parameter is also required. If it is not passed you would see the following error.

![powershell-installjcagent-nokey](images/ps_installjcagent_nokey.png)

The `-JumpCloudConnectKey` parameter must be 40 characters and is validated. If the key is less than 40 you would see the following error.

![powershell-jumpcloudconnectkey-char](images/ps_jumpcloudconnectkey_char.png)

If a `-JumpCloudConnectKey` param is provided & `-InstallJCAgent $true`, the script will attempt to install the JumpCloud agent with the key. If after 30s the installer and agent do not check in to the JumpCloud console you would see the following error.

![powershell-jumpcloudconnectkey-error](images/ps_jumpcloudconnectkey_error.png)

The installer process will be ended and script exited. This could be because the connect key is not correct or internet access is not present.

If `-InstallJCAgent $true` & a valid connect key is provided but the system already has the jumpcloud agent installed on the system. The script would output to the log & not re-install the jcagent and continue to the next migration step.

![powershell-jumpcloudagent-installed](images/ps_jumpcloudagent_installed.png)

The script will continue to the profile migration step with no errors and call USMT steps if there are no issues, it would look something like this.

![powershell-noerror](images/ps_noerror.png)
