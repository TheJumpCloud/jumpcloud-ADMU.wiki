Introduced in version JumpCloud ADMU v1.5.0 there is now an ability to 'convert' the user profile. This will do the following:

* Redirect new local account to previous domain profile
* Keep intact all appdata and profile data
* Register original user UWP windows apps to new user

Benefits:
+ Not require storage space to duplicate the domain profile.
+ Signifigantly faster as pointers and registry is being redirected vs moved.
+ Appdata stays intact, no required custom xml to target appdata folder.
+ The convert process does NOT require a healthy secure channel on a system, this means the system can be offline from a DC for past 30 days and you can still convert the profile.
+ The C:\Users\USERNAME\ directory is also updated to the new username to match the username.
+ Ability to target user session on first logon after profile conversion via scripts

What does not convert:
- Default applications still reset to default

Can I reverse the conversion after it has been done?
- Currently the proccess can not be reveresed, this will likely be added in a future release.

Will this take over the ability to duplicate and convert profiles?
- In our first release we will allow both the duplication or conversion of domain profiles. As we develop further the conversion process and add the ability to roll back, it most likely will eventually take over the duplicate ability and allow a further simplified UI.

What will be added and improved in the future?:
- Logon 'splash screen'.
- Potential to allow user to sign in and JC bind on first logon.
- Further speed improvement to registry redirection tasks to reduce overall time for conversion.
- Further ability to rename, redirect local and domain profiles on the system.

What does this look like?
![convert_1](images/150_2.png)

By selecting the 'Convert Profile' checkbox the ADMU will not utilize the USMT. You can still choose to install the jcagent, leave the domain and force a reboot.

Make sure to select a domain profile and enter the new local account userame in the textbox. The Local account password will be used until the new account is bound to JC via the console.

You can see in the example above the system has a 'broken secure channel' but the conversion will still work as it is now reliant on the SID and not a domain username lookup. The System account could also show as a SID if it can't be resolved by the local cache on the system, in that case you can still see the 'local path' to identify the profile you are converting.


