The following example scenario should provide insight into how the ADMU tool works. The example assumes the following:

A domain-joined system 10PRO18091 on domain JCADB2.local with local domain account named JCADB2\bob.lazar and a local account named 10PRO18091\Administrator.

Using the ADMU, the domain-joined account JCADB2\bob.lazar is to be copied to a local account 10PRO18091\blazar. The system is scheduled to be removed from the JCADB2.local domain. JumpCloud should then be installed and automatically take over the local 10PRO18091\blazar account.

Example Migration Scenario:

* Convert JCADB2\bob.lazar to 10PRO18091\blazar
* Remove System from JCADB2.local domain
* Install JumpCloud agent onto system

![image15](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_15.png)

![image16](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_16.png)

ADMU GUI utility is launched

![image17](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_17.png)

Both local & domain user accounts on the system are displayed in the ADMU GUI. Thee username, last login, profile status and domain roaming fields are collected and presented in the ADMU GUI. System information is listed detailing the computer name, domain name & if USMT is currently present on the system.

‘USMT status’ is listed as true if Microsoft Active Directory Migration Tool (ADMT) & User State Migration Tool (USMT) are found on the system in the required location. If ‘USMT status’ is false, the required tools and prerequisites will be downloaded and installed in the next steps.

The 'JumpCloud Connect Key' is specific to your organization and can be found in the systems, new system, [windows aside](https://console.jumpcloud.com/#/systems/new).

![image18](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_18.png)

The ‘Accept EULA’ checkbox allows true or false to be selected. More Info will link to more specifics on the EULA in this document.

The 'Install JCAgent' checkbox will install the JumpCloud system agent and its prerequisites using the 'JumpCloud Connect Key' to associate with the corresponding organization.

The 'Leave Domain' checkbox will force the system to unbind the from the domain, this is required for the JCAgent service to start.

The 'Force Reboot' checkbox will force the system to reboot with a countdown after the 'leave domain' step, a reboot is required for the domain bind to be removed and jcagent to start.

The 'Local Account Username' is the desired local profile name that should match with the JumpCloud username. This will allow JC to takeover this account and sync the password when bound.
The 'Local Account Password' is the password used for the newly created account. Once JC has take over the new account the password would stay in sync with the JC user that is bound and matches.

![image19](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_19.png)

When a domain profile is selected and parameters inputted correctly, the ‘Migrate Profile’ button will become active and can be clicked this will pass the entered parameters to the migration script.

## ADMU Steps - What is the script doing?

* Checks if USMT is installed on the system and present in C:\Program Files (x86)\Windows Kits\10\User State Migration Tool\
* If not present ‘Windows ADK’ installer is downloaded. The ‘Accept EULA’ value is checked.
* True, the USMT will be installed silently with no user interaction required
* False, the USMT will be installed and require user interaction

### ADK & USMT INSTALLER

![image20](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_20.png)

If the system already has ADK/USMT installed on the system but is not located in the default install directory the script will error and return:

```powershell
LOG: 'Microsoft Windows ADK  - User State Migration Tool not found in C:\Program Files (x86)\Windows Kits\10\. Make sure it is installed correctly and in the required location.'
```

If ‘Accept EULA’ parameter is equal to $false or not present the end user will see:

```powershell
LOG: 'Installing Windows ADK at C:\Program Files (x86)\Windows Kits\10\ please complete GUI prompts & accept EULA within 5mins or it will exit.'
```

Specify Install Location:
![install-location-adk](images/adk_install.PNG)

Privacy Options:
![privacy-options-adk](images/adk_install2.PNG)

License Agreement:
![license-agreement](images/adk_install3.PNG)

Select the "User State Migration Tool (USMT)"
![feature-selection](images/adk_install4.PNG)

Install progress should be displayed
![adk-install-progress](images/adk_install6.PNG)

Finally, close the ADK installer after installation is complete.
![launch-guid-adk](images/adk_install7.PNG)

Once the ADK is installed, the script will continue to the next steps and output to the log:

```powershell
LOG: 'Microsoft Windows ADK - User State Migration Tool ready to be used.'
```

If the end user does not complete the above steps in 5mins the script will timeout and exit. The ADMU would have to be run from the beginning in order to complete a profile migration.

If ‘Accept EULA’ is equal to $true the ADK/USMT will be installed silently to a default location and simply show in the log it was installed or error accordingly.

```powershell
Log: 'Installing Windows ADK at C:\Program Files (x86)\Windows Kits\10\ silently. By using "$AcceptEULA = "true" you are accepting the "Microsoft Windows ADK EULA". This process could take up to 3mins if .net is required to be installed, it will timeout if it takes longer than 5mins.'
```

If installed on the system, the Windows ADK should display in the Control Panel > Add & Remove Programs Entry:

![image29](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_29.png)

Windows ADK and USMT should also be installed under C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\User State Migration Tool:

![image30](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_30.png)

Next the ADMU will run the ‘Scanstate’ command from the ‘User State Migration Tool using the passed in parameters.

```powershell
Log: 'Starting scanstate tool on user '$netbiosname + '\' + $DomainUserName'
```

```powershell
Log: 'Scanstate Command: .\scanstate.exe c:\Windows\Temp\JCADMU\store /nocompress /i:miguser.xml /i:migapp.xml /l:c:\Windows\Temp\JCADMU\store\scan.log /progress:c:\Windows\Temp\JCADMU\store\scan_progress.log /o /ue:*\* /ui:' $netbiosname /c'
```

During this step, the ADMU captures the current state of the selected profile and creates a copy in c:\windows\temp\JCADMU\

If the size of the profile exceeds the remaining disk space, the copy could fail. If the ADMU succeeds, the captured profile is eventually deleted and space recovered.

Although this duplication requires additional time and storage space, it provides admins the ability to revert and return the system to the original state.

![image31](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_31.png)

UPDATE TO C:\WINDOWS\TEMP\JCADMU\

```powershell
LOG: 'Scanstate tool completed on user' $netbiosname + '\' + $DomainUserName
```

Next the ‘Loadstate’ command is run against the previously captured profile from above.

```powershell
LOG: 'Starting loadstate tool on user ' $netbiosname + '\' + $DomainUserName + ' converting to ' + $localcomputername + '\' + $JumpCloudUserName)
```

```POWERSHELL
**LOG:** **'Loadstate Command:.\loadstate.exe c:\Windows\Temp\JCADMT\store /i:miguser.xml /i:migapp.xml /nocompress /l:c:\Windows\Temp\JCADMT\store\load.log /progress:c:\Windows\Temp\JCADMT\store\load_progress.log /ue:*\* /ui:' + $netbiosname + '\' + $DomainUserName + '/lac:$TEMPPASSWORD /lae /c /mu:' + $netbiosname + '`\' + $DomainUserName + '`:' + $localcomputername + '\' + $JumpCloudUserName)
```

![image33](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_33.png)

Once the conversion is completed, the newly converted/created user is added to the computers ‘User group’. The new account will display on the logon screen. The newly copied account can be logged into using the temporary password.

Depending on the selected options/parameters before migration the script will take the next required action.

If the JumpCloud agent is selected to install, the system ensures JumpCloud had not previously been installed. The system is also checks for the required ‘Microsoft Visual C++ Redistributable's version. If JumpCloud and the Microsoft Visual C++ Redistributable software package are not present they are downloaded and installed silently.

The agent is installed using the passed in Connect Key. If this key was incorrect the installer would fail and script stopped. A system must also have an internet connection to register the system to a JumpCloud tenant during this step.

![image34](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_34.png)

The JumpCloud agent service will not start if the system is bound to a domain and the ‘network category’ is 'DomainAuthenticated'.

![image35](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_35.png)

If the admin chooses to leave the domain or force reboot, the system will then do so. If the agent is able to check in, the system will show up in the JC console.

![image36](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_36.png)

Once the system checks in, the corresponding JumpCloud user can be bound to the system. If the username matches, the account will be ‘taken over’ and the password will update and sync with JumpCloud.

![image37](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_37.png)

The user can login with the same password as JumpCloud once in sync.

![image38](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_38.png)

If the above steps complete successfully, the system will be bound to JumpCloud and no longer a member of the active directory domain. As a backup, the system retains a local copy of the original cached domain profile. This can be seen as ‘Account Unknown’ in the user profiles screen, and the user's original name corresponding folder in ```C:\Users\.```. If an administrator is required to reverse or rejoin the system to the domain, the previously joined domain account can be accessed. If the migration process disrupts a business-critical application, rejoining the system to the domain would allow the original user to login to their old domain account.

![image39](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_39.png)

![image40](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_40.png)

Given the case that an administrator can rejoin the system to the domain, the JumpCloud agent will no longer function due to the network configuration changing back to DomainAuthenticated. The domain the profile would return to it's original state.

![image41](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_41.png)