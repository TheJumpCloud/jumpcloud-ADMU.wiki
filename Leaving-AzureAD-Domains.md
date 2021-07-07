## Leaving AzureAD Domain

If a system is bound to an AzureAD domain, the ADMU can forcefully remove the system from the domain so long as the ADMU is running as NTAuthority/System user. In most cases, the ADMU GUI is never run as NTAuthority/System. Administrator user rights are not equivalent to NTAuthority/System rights. 

### To manually leave AzureAD Domains

To manually force a system to leave an AzureAD domain, open the settings app on the local system, click "Accounts" and in the left hand column, select "Access work or school". Select the AzureAD instance to which the system is connected and follow the on-screen prompts to "Disconnect" from the AzureAD domain.