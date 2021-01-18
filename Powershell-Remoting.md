Powershell Remoting is a feature of powershell that allows powershell to be called on remote machines. By default it is enabled on server o/s but not workstations. This can be enabled on the system itself using the following cmd.
```powershell
Enable-PSRemoting –Force
```
It is also possible to utilize 'Windows Group Policy' to enable powershell remoting by creating a GPO like the following

Microsoft Domain GPO:
--------------------
Create a new GPO targeting OU containing systems

![new_gpo_winrm](images/new_gpo_winrm.png)

Edit the GPO with the following settings:
- Allow remote server management through WinRM
- WinRM (WS-Management) service set to automatic startup
- Firewall rule for Windows Remote Management on domain network profile locked down from Domain Controllers IP

![edit_gpo_winrm](images/edit_gpo_winrm.png)


Computer Configuration > Administrative Tools > Windows Components > Windows Remote Management (WinRM) > WinRM Service > Allow remote server management through WinRM:
![allow_winrm_1](images/allow_winrm_1.png)

Configure the IPv4 filters to allow workstations to connect to the management server.

![allow_winrm_2](images/allow_winrm_2.png)

Configure Allow CredSSP authentication to pass the new user credentials when creating the new user on the remote systems.

![credssp](images/credssp.png)

Computer Configuration > Policies > Windows Settings > Security Settings > System Services
![allow_winrm_3](images/allow_winrm_3.png)

Computer Configuration > Policies > Windows Settings > Security Settings > Windows Firewall with Advanced Security > Windows Firewall with Advanced Security
![allow_winrm_4](images/allow_winrm_4.png)

Add aditional firewall rule scope to limit the WinRM rule to only apply to the servers IP
![fwall_4](images/fwall_2.png)

Verify GPO is pushed to workstation using the 
```powershell
gpresult 
```
![allow_winrm_6](images/allow_winrm_6png.png)

