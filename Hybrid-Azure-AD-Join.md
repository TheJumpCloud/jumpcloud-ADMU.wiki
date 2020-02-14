A system that is both bound to a domain and Azure AD joined is considered to be Hybrid Azure AD Joined.
Hybrid Azure AD Joined systems can be be managed within ‘Azure AD’ however it is more limited than the other windows 10 join options (Can't sign into the system with Azure AD account). A user profile in this state would not be supported by JumpCloud takeover. It would require the ADMU to unbind and convert the domain based profile on the system to achieve JumpCloud takeover. 

https://docs.microsoft.com/en-us/azure/active-directory/devices/concept-azure-ad-join-hybrid