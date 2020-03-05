The powershell scripts of the ADMU would need to either be
- Pushed and hosted on each workstation locally
- Hosted on UNC share and called from the network share


```powershell
#Creates local folder
New-Item c:\Share\ -ItemType directory
```

``` powershell
#Creates smbshare
new-smbshare -Name 'jumpcloudADMU' -Description 'Jumpcloud ADMU' -Path c:\Share\support\admu
```

Microsoft Domain GPO:
--------------------
Create a new GPO targeting OU containing systems
![admu_copy](images/admu_copy.png)

Edit the GPO with the following settings:
- Allow remote server management through WinRM
- WinRM (WS-Management) service set to automatic startup
- Firewall rule for Windows Remote Management on domain network profile

![admu_copy2](images/admu_copy2.png)
![admu_copy3](images/admu_copy3.png)
![admu_copy4](images/admu_copy4.png)
![admu_copy5](images/admu_copy5.png)