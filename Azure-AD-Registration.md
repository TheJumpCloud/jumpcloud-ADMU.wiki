A system can also be ‘registered’ to ‘Azure AD’, this is primarily for BYOD devices in which complete control of the system is not required or present. This can be done in windows 10 under Settings, Accounts, Access work or school, Connect. Once signed in the system would be registered, this registration is independent of the profile and simply associated to the underlying system profile. This means that as long as the parent profile is managed by JumpCloud it can co-exist vs the ‘[Azure AD Join](https://github.com/TheJumpCloud/jumpcloud-ADMU/wiki/azure-ad-join)’ scenario can not and requires account conversion.

![image2](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_2.png)

![image3](https://github.com/TheJumpCloud/jumpcloud-admu/blob/master/images/img_3.png)

https://docs.microsoft.com/en-us/azure/active-directory/devices/concept-azure-ad-register