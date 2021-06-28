

### Launching the ADMU GUI

To use the GUI, run the gui_jcadmu.exe file as administrator from the [latest release](https://github.com/TheJumpCloud/jumpcloud-ADMU/releases). On windows 10 'smartscreen' can alert the user the file is high risk. The executables publisher can be verified to ensure it came from jumpcloud Inc.

Chrome/Edge .exe download alert:

![download_keep](images/download_keep.png)

Windows Smartscreen alert:

![smartscreen_keepanyway](images/smartscreen_keepanyway.png)
![smartscreen_windows_runanyway](images/smartscreen_windows_runanyway.png)

The ADMU can be launch via PowerShell as long as the support scripts are also in the same folder.
The 3 required scripts are:

- Form.ps1
- Functions.ps1
- Start-JCADMU.ps1

![powershell-launch-gui](images/PS_launch_gui.PNG)

### Using the ADMU GUI

Once the ADMU GUI launches you will see a list of the accounts on the system and various options and required fields.

System information such as, the domain, C:\ free disk space and local profile paths/ sizes are also displayed.

Refer to the [parameter documentation](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU/Docs/Start-Migration.md) for an explanation of each setting and configurable option. By default [Convert Profile](./Convert-Profile.md) is selected - this is the preferred method of converting a domain profile to local profile. If unselected, the ADMU will utilize the Windows User State Migration Tool to copy profile data.

![not-domaine-joined-gui](images/1.6.4.png)

The 'Migrate Profile' button will not be active until all of the following are true:

- Unique Local Account Username entered
- Domain account selected
- JumpCloud Connect Key 40 chars entered (If InstallJCAgent checkbox is selected)

A healthy Secure Channel is required to run the tool without the "Convert Profile" option. Further information about this [Secure Channel](https://github.com/TheJumpCloud/jumpcloud-ADMU/wiki/computer-account-secure-channel) and how to repair it can be found in the link. Repairing the Secure Channel requires an active connection to a domain controller.
