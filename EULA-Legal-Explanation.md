The ADMU tool utilizes multiple Microsoft utilities and installers depending on the deployment scenario and system state. In order to provide a silent/zero touch option for migration, the $acceptEULA value can be used. 

If the $acceptEULA parameter is not passed into the ADMU, the user will have to interactively accept the Microsoft EULA relating to the 'Microsoft Windows ADK'. All Microsoft software/tooling is sourced and downloaded from Microsoft and used in its complete form with no modification to the code. 

By using the acceptEULA = $true flag, the ADMU tool will also install .net framework & C++ runtimes if required for the JumpCloud system agent install.

![image24](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_24.png)

[Microsoft EULA PDF Link](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/Microsoft%20Windows%20ADK%20EULA.pdf)

[Microsoft EULA RTF Link](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/Microsoft%20Windows%20ADK%20EULA.rtf)