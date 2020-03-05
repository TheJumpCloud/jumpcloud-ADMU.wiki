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
- Computer Config, Preferences, Windows Settings, Files

![admu_copy2](images/admu_copy2.png)

![admu_copy3](images/admu_copy3.png)

- Change get action to replace
- Edit source files to the UNC Share created above
- Fill in the destination folder. 

![admu_copy4](images/admu_copy4.png)

- Verify GPO pushed & folder exists locally

![admu_copy5](images/admu_copy5.png)
