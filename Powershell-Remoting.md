Powershell Remoting is a feature of powershell that allows powershell to be called on remote machines. By default it is enabled on server o/s but not workstations.

The advanced deployment scripts also rely on CredSSP to initialize the new user account and pass the temporary credentials to the client system. The basic idea is winRM utilizes CredSSP to pass the credentials from a 'winrm client' to delegate and use on a 'winrm server'.

It is possible to utilize 'Windows Group Policy' to enable powershell remoting and CredSSP by creating a GPO like the following

Microsoft Domain GPO:
--------------------
Create a new GPO targeting OU containing systems to be migrated

The GPO will Turn on WinRM and allow CredSSP to be used. It will also make a firewall exception to allow the WinRM traffic from the host that is initiating the advanced deployement scripts.

![new_gpo_winrm](images/new_gpo_winrm.png)

Edit the GPO with the following settings:
- Allow remote server management through WinRM
- WinRM (WS-Management) service set to automatic startup
- Firewall rule for Windows Remote Management on domain network profile locked down from Domain Controllers IP

![edit_gpo_winrm](images/edit_gpo_winrm.png)


Computer Configuration > Administrative Tools > Windows Components > Windows Remote Management (WinRM) > WinRM Service > Allow remote server management through WinRM:
![allow_winrm_1](images/allow_winrm_1.png)

Configure the IPv4 filter to * to allow the WinRM listener to respond to requests.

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
gpresult /r /scope:computer
```
![allow_winrm_6](images/allow_winrm_6png.png)

Domain Controller or Management host GPO or LGPO settings:
--------------------
The following settings should be set on the 'WinRM client' or system that will be running the advanced deployment script

Edit the GPO or LGPO with the following settings:
- Allow delegating fresh credentials
- Allow CredSSP authentication

Computer Configuration > Administrative Tools > System > Credentials Delegation > Allow delegating fresh credentials:
Add a SPN to the server list to scope it to all systems within the domain e.g. WSMAN/*.jcadb2.local

![fresh_creds_1](images/delegatefreshcreds.png)


Computer Configuration > Administrative Tools > Windows Components > Windows Remote Management (WinRM) > WinRM Client > Allow CredSSP authentication:

![credssp_2](images/dc_allowcredssp.png)


Troubleshooting Commands:
```powershell
winrm get winrm/config/client
winrm get winrm/config/service
Test-WSMan -computername 'COMPUTERNAME'
Enter-PSSession -Computername 'COMPUTERNAME'
Invoke-Command { whomami } -Computer '10ent17091.jcadb2.local' -Authentication credssp -Credential "jcadb2\administrator"
```
```powershell
Get-WSManCredSSP
```
![credssp_3](images/get-wsmancredssp.png)