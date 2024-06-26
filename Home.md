# JumpCloud Active Directory Migration Utility - JCADMU

![admu-landging-image](images/ADMU-landing.png)

### Who should use it?

The JumpCloud Active Directory Migration Utility (ADMU) is designed for Active Directory or Entra ID (Azure AD) migration scenarios, it can be utilized by admins who wish to migrate off AD or Entra ID and onto JumpCloud while keeping user profiles intact.

### What is it?

The ADMU is designed to convert Windows non-local user profiles to local profiles which can then be managed by JumpCloud.

### Why do I need it?

JumpCloud has the ability to sync and bind to Windows local accounts. However, in migration scenarios where the system is currently bound to active directory or Entra ID , the account can not be taken over. Instead, numerous steps must be taken to prepare and convert the target profile to a state which can be taken over and bound to JumpCloud. The JumpCloud Active Directory Migration Utility automates the otherwise tedious steps to convert AD/ Entra ID profiles to local profiles.

Continue to [Getting Started](Getting-Started) for in further information about the tool and its use.

### How do I download it?

Check out the [releases](https://github.com/TheJumpCloud/jumpcloud-ADMU/releases) page for the executable GUI. The PowerShell Gallery contains the [latest PowerShell version of the tool](https://www.powershellgallery.com/packages/JumpCloud.ADMU).

### What are the limitations

For known issues and limitations, please see the [Limitations of Account Conversion](./Limitations-of-User-Account-Conversion.md) documentation.

### Have questions? feature request? issues?

Please use the Github issues tab, email [support@jumpcloud.com](support@jumpcloud.com) or the [feedback form](https://github.com/TheJumpCloud/jumpcloud-ADMU/wiki/feedback-form).
