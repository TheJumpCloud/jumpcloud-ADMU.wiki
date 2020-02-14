When a computer is bound to AD, it forms a Secure Channel between the system and the domain controller. Once this channel has been established, it renews automatically. By default, this Secure Channel is renegotiated every 30 days and is renewed before the expiration date. AD systems with a Secure Channel to the domain controller can securely execute Active Directory tasks, jobs and queries. If the Secure Channel is not renewed the system and domain controller relationship may exist in a broken state.

The JumpCloud ADMU requires that a Secure Channel between a system and the domain controller exists. If the Secure Channel is broken, queries regarding the domain accounts on a system will fail and the Microsoft User State Migration Tool [(USMT)](https://docs.microsoft.com/en-us/windows/deployment/usmt/usmt-overview) will not work as expected.

Before the ADMU tool executes, both the GUI and CLI tools confirm the existence of this Secure Channel relationship. The ADMU will produce an error if it detects a gap between the system and domain controller relationship.

How do I repair the Secure Channel?
If the system's Secure Channel is in a broken state, the Secure Channel can likely be restored. In order to restore the Secure Channel, the system must be able to connect to the domain controller.

A PowerShell command can be run on the target system to repair the Secure Channel:

**Option 1:**

```powershell
Test-ComputerSecureChannel -Repair -Credential (Get-Credential)
```

The command should return True if successful.

If the following PowerShell command is ran:

```powershell
Test-ComputerSecureChannel -Verbose
```

The command should return "The Secure Channel between the local computer and the domain is in good condition."

**Option 2:**

```powershell
Reset-ComputerMachinePassword –server -credential (Get-Credential)
```

If the Secure Channel is repaired, the JumpCloud ADMU tool should execute without error.

Additional information about [Secure Channel](https://social.technet.microsoft.com/wiki/contents/articles/24644.detailed-concepts-secure-channel-explained.aspx) can be found on Microsoft's TechNet site.
