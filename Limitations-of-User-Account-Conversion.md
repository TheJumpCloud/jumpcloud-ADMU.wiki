There are limitations to consider when using the USMT utility for user account conversion. Because of this it is recommended to follow a one, some, many approach for migration to understand what and how the tool can and can not do in your specific environment. This is where further investigation needs to be done on streamlining and improving/documenting common scenarios and workarounds.

 It would be possible to utilize the tool on a testing machine, convert a local account, keep the system bound to the domain and run both accounts in parallel. Investigate and be sure the newly converted ‘local account’ runs all applications and has all files as expected. Then switch over to that account and unbind from the domain. Providing this phased approach could help reduce friction and uncertainty in the process.

 Windows start menu layout will be lost & not migrated.

 Windows default apps, on first profile load the `default application` associations will be lost. These will need to be reconfigured in the `settings` application.

![image42](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_42.png)

 Applications that are installed and ran from the appdata directory may not migrate fully. E.g. Onedrive & Microsoft Teams. This may result in the need to resync, reinstall or update shortcuts for the new profile.

 After converting the account, outlooks .ost offline cache file must be recreated and the account re-logged into. However the office activation and association should still be present but require a reauth.

[https://blogs.technet.microsoft.com/askds/2010/02/11/usmt-ost-and-pst/](https://blogs.technet.microsoft.com/askds/2010/02/11/usmt-ost-and-pst/)

![image43](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_43.png)

 Outlook .ost file