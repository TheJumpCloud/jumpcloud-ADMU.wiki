The ADMU GUI is a Powershell based executable that utilizes Windows Presentation Foundation (WPF) to collect input parameters and pass those to the ADMU powershell code. 

The ADMU GUI should only be run on domain joined systems. If the GUI is ran on a system that is not domain joined, the utility will not let the user continue - The only option is to quit the application.

![image7](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_7.png)

### Launching the ADMU GUI

To use the GUI, run the .exe file on your system as administrator from the [latest release](#FIXME). It is currently required to unblock the Security setting stating: `This file came from another computer and might be blocked to help protect this computer`. The ADMU GUI may be flagged by antivirus software and need to be excluded. Code signing will addressed these issues in a future release.

![image48](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_48.png)

To resolve this right click on the .exe that you wish to run and select "Properties".


![image47](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_47.png)

On the security tab check the box for "Unblock" click "Ok" and you will be able to open the .exe


