A system can also be ‘registered’ to ‘Azure AD’. This use case is primarily for BYOD devices in which complete control of the system is not required. 

A system may be Azure AD registered in Windows 10 under Settings, Accounts, Access work or school, Connect. This registration is independent of a user profile and simply associated to the underlying system profile. As long as a profile is managed by JumpCloud it can co-exist with Azure AD Registered devices, whereas the ‘[Azure AD Join](https://github.com/TheJumpCloud/jumpcloud-ADMU/wiki/azure-ad-join)’ scenario requires account conversion.

![image2](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_2.png)

![image3](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_3.png)

https://docs.microsoft.com/en-us/azure/active-directory/devices/concept-azure-ad-register