## Account Conversion

Introduced in JumpCloud ADMU v1.5.0 there now exists an added feature to 'convert' the user profile. This will do the following:

* Redirect new local account to previous domain profile
* Keep AppData and profile data intact
* Register previous user UWP windows apps to new local user
* Grant new local user access to previous domain profile's registry keys
* (optionally and recommended) create a system restore point using the `Checkpoint-Computer` PowerShell command

At a high level, the difference between Migration and Conversion is copying data vs updating pointers. Migration, (the default behavior if "Convert Profile" is not selected) will create a copy of the user's data and AppData (only if specified using USMT Custom XML). By contrast, the "Convert Profile" feature will create a net new user account and point to the selected domain account for login. The selected domain user's profile including preferences, AppData and general personalizations should remain intact and accessible through the new local account after conversion.

## Features

* Storage space is no longer a concern since the domain user's data is not copied to a new profile
* "Conversion" Migrations are much faster than "USMT Migrations" (default behavior) since user's files are not copied.
* AppData stays intact, custom xml is not required to copy AppData items.
* The convert process does NOT require a healthy secure channel on a system. A system can be disconnected from a domain controller past 30 days and user profiles can still converted.
* The C:\Users\USERNAME\ directory is also updated to the new username to match the username.
* Ability to target user session on first logon after profile conversion via scripts

### What does this look like

By selecting the 'Convert Profile' checkbox the ADMU will not utilize the User State Migration Tool (USMT). You can still choose to install the JCAgent, leave the domain, force a reboot and/or create a system restore point.

![convert_1](images/150_2.png)

Select a domain profile and enter the new local account username in the text-box. The temporary Local account password will be used until the new account is bound to JC via the console.

Users on systems with a 'broken secure channel' can be converted using the ADMU "Convert Profile" feature by identifying the user's SID. The System account could also show as a SID if it can't be resolved by the local cache on the system, in that case you can still see the 'local path' to identify the profile you are converting.

### Notes

#### Requirements

An account eligible for conversion must not be loaded. In other words, this account can not be logged in or it's user hives loaded in HKEY_USERS. The first step of the conversion process will make a backup of the users registry hives. If this step does not complete the conversion process will exit without making changes. If the account to migrate is loaded the `NTUSER.DAT` and `UsrClass.dat` files can not be copied and thus the ADMU will exit.

The following files are checked before conversion:

* "C:\Users\userToConvert\NTUSER.DAT"
* "C:\Users\userToConvert\AppData\Local\Microsoft\Windows\UsrClass.dat"

They are saved to:

* "C:\Users\userToConvert\NTUSER.DAT.BAK"
* "C:\Users\userToConvert\AppData\Local\Microsoft\Windows\UsrClass.dat.bak"

#### Default Applications*

Default applications, such as browser preferences will be reset after conversion. There may exist a method to pass user default application preferences to the migrated account but more work is required before rolling that into a ADMU release.

#### Reverting Conversion

After converting an account with the ADMU, the conversion process to get the account and it's data back to a directory account is currently completely manual. In the first pass at account conversion, we will allow both the duplication or conversion of domain profiles. As we develop further the conversion process and add the ability to roll back, this conversion process may eventually take over the duplicate ability and allow for a simplified UI.

If account reversion is necessary back to a domain account is necessary, either restore the system from a system backup image prior to the account conversion. Alternatively, attempt to restore by reverting to the system restore point taken before the ADMU converted the user. It's likely the case that the domain user's registry will need to be restored before the domain account is able to login again. To restore the registry, browse into the user's directory with an administrators account, remove or rename the .DAT files that were created during conversion and restore the .DAT.bak files to their original filenames. For example:

Rename:

* "C:\Users\userToConvert\NTUSER.DAT" -> "C:\Users\userToConvert\NTUSER.DAT.OLD"
* "C:\Users\userToConvert\AppData\Local\Microsoft\Windows\UsrClass.dat" -> "C:\Users\userToConvert\AppData\Local\Microsoft\Windows\UsrClass.dat.old"

Restore the backup registry hives by renaming:

* "C:\Users\userToConvert\NTUSER.DAT.BAK" -> "C:\Users\userToConvert\NTUSER.DAT"
* "C:\Users\userToConvert\AppData\Local\Microsoft\Windows\UsrClass.dat.bak" -> "C:\Users\userToConvert\AppData\Local\Microsoft\Windows\UsrClass.dat"

The "userToConvert" may need to be reverted to it's original path name if it was changed during conversion. For example:

The domain user Alec.Baldwin was converted to local user Bob.Evans through ADMU conversion, in this case, the system restore point will restore the "C:\Users\Alec.Baldwin" folder and the "C:\Users\Bob.Evans" will contain files from the domain user. The account folders would have to me merged before the domain user could login again and use their files.

*Note*: in 1.6.2 and 2.0.0 versions of the ADMU, the registry backup functionality changed slightly to first make backup copies of the user registry files. Those backup files are modified during account conversion. If conversion was successful, the original NTUSER.DAT and UsrClass.dat files are renamed to NTUSER_original.DAT and UsrClass.dat respectively. Lastly the backup files NTUSER.DAT.BAK and UsrClass.dat.bak are renamed to NTUSER.DAT and UsrClass.dat respectively. Should the ADMU fail to convert before this rename step, the original profile files should remain untouched.

#### Planned but not-yet-implemented Features

* Logon 'splash screen'.
* Sign in and JC bind to user after conversion and during logon.
* Improve registry conversion time.
* Further ability to rename, redirect local and domain profiles on the system.
* potential to reverse the account to the domain state.

#### Notes on System Restore

In Windows 10 (by default) system restore points can only be created once per day. If you've run system restore on a given day and tell the ADMU to create a restore point, it will error out. Similarly if, system restore is disabled on your system, this feature will not work.

![convert_1](images/150_3.png)

### Changes to  Registry

The process of converting a user account requires several changes to the registry. After running the tool you can expect the following keys to be created:

* HKLM:\SOFTWARE\Microsoft\Active Setup\Installed Components\ADMU-AppxPackage
* HKU:\theSIDOfTheNewLocalUser\SOFTWARE\JCADMU

#### Universal Windows Platform (UWP) App requirements

To migrate the previous domain user's UWP apps to the new local user, we create the following registry key:  `HKLM:\SOFTWARE\Microsoft\Active Setup\Installed Components\ADMU-AppxPackage`

This key contains a hard link to the uwp_jcadmu.exe. This exe is nothing more than the uwp_jcadmu.ps1 file wrapped as an exe and stored in your C:\Windows directory. During account conversion, the tool takes stock of the UWP apps registered to the selected user for conversion. There should be about 100 or so of these UWP apps registered to any one account.

On first login, Windows checks to see if this installed component key exists in the user hive, if it doesn't, windows calls the uwp_jcadmu.exe and sets the version to `"1,0,00,0"` or whichever version is set under the `HKLM:\SOFTWARE\Microsoft\Active Setup\Installed Components\ADMU-AppxPackage` key.

The uwp_jcadmu.exe will only execute if a the current user hive contains the `HKCU:\SOFTWARE\JCADMU\` key. This key is only set on new accounts created converted with the ADMU. Those converted account will take a bit longer to boot when they are first logging in as windows registers UWP apps from the previous domain account to the local account.

All other accounts on the system will run the uwp_jcadmu.exe but immediately exit since those accounts will not have the `HKCU:\SOFTWARE\JCADMU\` key in their registry hive. This key on the converted user account will contain links to the previous domain profile path location and SID.

![convertedUserReg](images/150_4.png)

#### Azure AD UWP App Conversion

Due to a limitation in how the PowerShell function: `Get-AppxPacakges` works, it's recommended that AzureAD accounts be 'joined' to AzureAD before converting the AzureAD user to a local user. `Get-AppxPackages` can identify a standard local and domain account by it's SID but not not an AzureAD account by SID. If converting an AzureAD account while 'unbound' from the AzureAD domain, the converted account will register UWP apps assigned to all users. In this edge case, a converted user could be missing several Windows Store Apps upon login, these can be downloaded from the store again.

#### User Registry Hive

During conversion, the user registry hive is combed through to find instances where the user being converted has access to registry keys. The ADMU will 'copy' that user's access and 'paste' the same access control to the new user account.

For example:

Say we are converting a domain user JCADB2\alec.baldwin to a local account with the same name 'alec.baldwin'. The ADMU would comb through each user registry key where JCADB2\alec.baldwin has explicit access to a registry key and copy that access to a new access control for LOCALSYSTEM\alec.baldwin. In this way we ensure that local account should have the same access as the domain user. Currently this is the most time-consuming part of the conversion process and subject to change over time.
