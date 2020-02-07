 * Checks if USMT is installed on the system and present in C:\adk\Assessment and Deployment Kit\User State Migration Tool\
 * If not present ‘windows ADK’ installer is downloaded. The ‘Accept EULA’ value is checked.
 * True, the USMT will be installed silently with no user interaction required
 * False, the USMT will be installed and require user interaction



### ADK & USMT INSTALLER



![image20](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_20.png)

 If the system already has ADK/USMT installed on the system but is not located in the default install directory the script will error and return:

```powershell
LOG: 'Microsoft Windows ADK  - User State Migration Tool not found in c:\adk. Make sure it is installed correctly and in the required location.'
```

If ‘Accept EULA’ parameter is equal to $false or not present the end user will see:

```powershell
LOG: 'Installing Windows ADK at c:\adk\ please complete GUI prompts & accept EULA within 5mins or it will exit.'
```

![image22](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_22.png)

![image23](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_23.png)

![image24](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_24.png)

![image25](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_25.png)

![image26](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_26.png)

![image27](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_27.png)

 Once this is completed the script will continue to the next steps and output to the log:

```powershell
LOG: 'Microsoft Windows ADK - User State Migration Tool ready to be used.'
```

 If the end user does not complete the above steps in 5mins the script will timeout and exit and have to be run again from the beginning.

 If ‘Accept EULA’ is equal to $true the ADK/USMT will be installed silently to a  default location and simply show in the log it was installed or error accordingly.

```powershell
Log: 'Installing Windows ADK at c:\adk\ silently. By using "$AcceptEULA = "true" you are accepting the "Microsoft Windows ADK EULA". This process could take up to 3mins if .net is required to be installed, it will timeout if it takes longer than 5mins.'
```

 If installed on the system it would show:

![image29](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_29.png)

 Control Panel  Add remove programs Entry

![image30](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_30.png)

 C:\adk installed folders

 Next the ADMU will run the ‘Scanstate’ command from the ‘User State Migration Tool using the passed in parameters.

```powershell
Log: 'Starting scanstate tool on user '$netbiosname + '\' + $DomainUserName'
```

```powershell
Log: 'Scanstate Command: .\scanstate.exe c:\Windows\Temp\JCADMU\store /nocompress /i:miguser.xml /i:migapp.xml /l:c:\Windows\Temp\JCADMU\store\scan.log /progress:c:\Windows\Temp\JCADMU\store\scan_progress.log /o /ue:*\* /ui:' $netbiosname /c'
```

 This step is capturing the current state of the profile and making a copy in c:\windows\temp\JCADMU\


 It is possible that if the profile is very large in size and the available disk space is not enough, the capture could fail. If the ADMU succeeds the captured profile is eventually deleted and space recovered.


Although this adds ‘duplication’ time and space it also provides the ability if there is an issue or error the ability to revert and return the system to the original state.

![image31](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_31.png)

![image32](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_32.png)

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

 Once the conversion is completed the newly converted/created user is added to the computers ‘User group’. This allows the new account to show up on the logon screen and be used.

Depending on the passed options/paramaters the script will take the next required action.

If the JumpCloud agent is selected to install. The system is checked to make sure it is not previously installed. The system is also checked for the required ‘Microsoft Visual C++ Redistributables’. If they are not present they are downloaded and installed silently.

 They agent is then installed using the passed in Connect Key. If this key was incorrect the installer would fail and script stopped. They system must also have an internet connection to register the system on JumpCloud during this step.

![image34](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_34.png)

 Currently by design the JumpCloud agent service will not start if the system is bound to a domain and the ‘network category’ is 'DomainAuthenticated'.

![image35](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_35.png)

 If the admin chooses to leave the domain or force reboot the system will then do so. If the agent is able to checkin (Not bound to domain) the system will show up in the JC console.

![image36](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_36.png)

 Once the system checks in, the coresponding Jumpcloud user can be bound to the system. If the username matches the account will be ‘taken over’ and the password will update and sync with jumpcloud.

![image37](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_37.png)

![image38](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_38.png)

 Now the user can login with the same password as JumpCloud once in sync.

![image39](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_39.png)

![image40](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_40.png)

 If the above steps complete successfully, the system will now be bound to JumpCloud and no longer bound to the active directory domain. However the system still has a local copy of the original cached domain profile. This can be seen as ‘Account Unknown’ in the user profiles screen, and the corresponding folder in ```C:\Users\.``` This is useful incase the administrator wants to reverse or rejoin the system and access the previous domain account. For example maybe the conversion process broke a business critical application and they need a way for the user to quickly get back to the previous state.

 In that case the administrator can just rejoin the system to the domain (the Jumpcloud agent will no longer function due to the network configuration changing back to DomainAuthenticated), but the profile will return to how it was.

![image41](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_41.png)