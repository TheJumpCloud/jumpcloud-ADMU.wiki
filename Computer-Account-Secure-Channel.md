When a computer is bound to AD, it forms a secure channel between the system and the domain controller. Once this channel has been established, it renews automatically. By default, this secure channel is renegotiated every 30 days and is renewed before the expiration date. AD systems with a secure channel to the domain controller can securely execute Active Directory tasks, jobs and queries. If the secure channel is not renewed the system and domain controller relationship exists in a broken state. 

The JumpCloud ADMU requires a secure channel between a system and the domain controller to exist. If the secure channel is broken, queries regarding the domain accounts on a system will fail and the Microsoft User State Migration Tool [(USMT)](https://docs.microsoft.com/en-us/windows/deployment/usmt/usmt-overview) will not work as expected.

Before the ADMU tool executes, both the GUI and CLI tools confirm the existence of this 'Secure Channel' relationship. The ADMU will produce an error if it detects a gap between the system and domain controller relationship.

How do I fix or repair the Secure Channel?
If the systems secure channel is in a broken state, the system must be able to connect to a domain controller.

A PowerShell command can be run on the target system to repair the secure channel:

**Option 1:**

```powershell
Test-ComputerSecureChannel -Repair -Credential (Get-Credential)
```

The command should return True if successful.

If the following powershell command is ran:

```powershell
Test-ComputerSecureChannel -Verbose
```

The command should return "The secure channel between the local computer and the domain is in good condition."

**Option 2:**

```powershell
Reset-ComputerMachinePassword –server -credential (Get-Credential)
```

If the secure channel is repaired, the JumpCloud ADMU tool should execute without error.

Additional information about [secure channel](https://social.technet.microsoft.com/wiki/contents/articles/24644.detailed-concepts-secure-channel-explained.aspx) can be found on Microsoft's TechNet site.
