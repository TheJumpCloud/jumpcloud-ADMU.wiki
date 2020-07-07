The ADMU GUI is a PowerShell based executable that utilizes Windows Presentation Foundation (WPF) to collect input parameters and pass those to the ADMU PowerShell code. The ADMU GUI is intended to be run on individual systems.

If the GUI is ran on a system that is not domain joined, the utility will not let the user continue - The only option is to quit the application.

![not-domaine-joined-gui](images/gui_nodomainjoined.png)

### Launching the ADMU GUI

To use the GUI, run the .exe file on your system as administrator from the [latest release](https://github.com/TheJumpCloud/jumpcloud-ADMU/releases). On windows 10 'smartscreen' can alert the user the file is high risk. The executables publisher can be verified to ensure it came from jumpcloud Inc.

Chrome/Edge .exe download alert:

![download_keep](images/download_keep.png)

Windows Smartscreen alert:

![smartscreen_keepanyway](images/smartscreen_keepanyway.png)
![smartscreen_windows_runanyway](images/smartscreen_windows_runanyway.png)


it is also possible to launch the GUI via PowerShell as long as the support scripts are also in the same folder.
The 3 required scripts are:

- Form.ps1
- Functions.ps1
- Start-JCADMU.ps1

![powershell-launch-gui](images/PS_launch_gui.PNG)

### Using the ADMU GUI

Once the ADMU GUI launches you will see a list of the accounts on the system and various options and required fields.
It will also display system information such as, the domain, USMT install status and C:\ free disk space.

It is also possible to now run the account conversion without installing the jumpcloud agent. This allows greater flexibility when testing, for example you could convert a domain account to local while remaining on the domain and not installing the agent to confirm the migration covers files as expected and give you an estimated run time. Following a phased approach to see the results are as expected, before fulling leaving the domain and switching over to a local account.

The 'Migrate Profile' button will not be active until all of the following are true:

- Unique Local Account Username entered
- Domain account selected
- Jumpcloud Connect Key 40 chars entered (If InstallJCAgent checkbox is selected)

![gui-migrate-profiles](images/gui_migrate_profile.PNG)

If a local profile is selected the button will show 'Select Domain Profile'

![gui-selected-local-accounts](images/gui_selected_local_account.PNG)

In certain scenarios where the system has been out of contact with the domain controller for a long time. The GUI may show under 'Domain Information' 'Secure Channel Healthy: False' This may require the secure channel to be repaired. Further information about this [Secure Channel](https://github.com/TheJumpCloud/jumpcloud-ADMU/wiki/computer-account-secure-channel) and how to repair it can be found in the link. Repairing the Secure Channel requires an active connection to a domain controller.
