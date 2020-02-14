The ADMU GUI is a PowerShell based executable that utilizes Windows Presentation Foundation (WPF) to collect input parameters and pass those to the ADMU PowerShell code. The ADMU GUI is intended to be run on individual systems.

If the GUI is ran on a system that is not domain joined, the utility will not let the user continue - The only option is to quit the application.

![not-domaine-joined-gui](images/gui_nodomainjoined.png)

### Launching the ADMU GUI

To use the GUI, run the .exe file on your system as administrator from the [latest release](https://github.com/TheJumpCloud/jumpcloud-ADMU/releases). It is currently required to unblock the Security setting stating: `This file came from another computer and might be blocked to help protect this computer`. The ADMU GUI may be flagged by antivirus software and need to be excluded. Code signing will addressed these issues in a future release.

![image48](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_48.png)

To resolve this right click on the .exe that you wish to run and select "Properties".

![image47](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_47.png)

On the security tab check the box for "Unblock" click "Ok" and you will be able to open the .exe

it is also possible to launch the GUI via PowerShell as long as the support scripts are also in the same folder.
The 3 required scripts are:

- Form.ps1
- Functions.ps1
- Start-JCADMU.ps1

![powershell-launch-gui](images/PS_launch_gui.PNG)

### Using the ADMU GUI

Once the ADMU GUI launches you will see a list of the accounts on the system and various options and required fields.
It will also display system information such as, the domain, USMT install status and C:\ free disk space.

The 'Migrate Profile' button will not be active until all of the following are true:

- Jumpcloud Connect Key 40 chars entered
- Local Account Username entered
- Domain account selected

![gui-migrate-profiles](images/gui_migrate_profile.PNG)

If a local profile is selected the button will show 'Select Domain Profile'

![gui-selected-local-accounts](images/gui_selected_local_account.PNG)

If a [Secure Channel](https://github.com/TheJumpCloud/jumpcloud-ADMU/wiki/computer-account-secure-channel) between a system and domain is not in a healthy state, GUI will not launch. Instead, a prompt will inform the user 'The system is domain bound however the secure channel between the domain & system is broken, this must be repaired for the tool to work. Do you require further information about this error?'

![gui-broken-secure-channel](images/gui_broken_secure_channel.png)

Upon selecting yes, the system will open the [Secure Channel](https://github.com/TheJumpCloud/jumpcloud-ADMU/wiki/computer-account-secure-channel) documentation with instructions on the issue and how to resolve it. Repairing the Secure Channel requires an active connection to a domain controller.
