# Computer Account Secure Channel

When a computer is bound to Active Directory, it forms a **Secure Channel** between the system and the domain controller. Once this channel has been established, it renews automatically. By default, this Secure Channel is renegotiated every 30 days and is renewed before the expiration date. AD systems with a working Secure Channel can securely execute Active Directory tasks, jobs, and queries. If the Secure Channel is not renewed, the system and domain controller relationship may exist in a broken state.

## How This Affects ADMU

**Important:** The ADMU tool **does not require a working Secure Channel** to perform migrations. This is a key advantage that allows ADMU to migrate users even on systems that have been disconnected from the domain for extended periods.

### Identifying Broken Secure Channels

The current state of the Secure Channel is shown in the ADMU GUI under the **System Information** panel:

- **Working Secure Channel**: Domain user accounts display as readable usernames (e.g., `DOMAIN\username`)
- **Broken Secure Channel**: Account names display as Security Identifiers (SIDs) instead (e.g., `S-1-5-21-...`)

> **Note:** If you see SIDs instead of usernames in the GUI, the Secure Channel is broken. However, ADMU can still successfully migrate these accounts.

![gui_secure_channel](images/admu_gui_v200_secureChannel.png)
_Note: Screenshot displays an older version of the ADMU GUI_

## Repairing the Secure Channel (Optional)

While **not required for ADMU migration**, you may want to repair the Secure Channel if you need to perform other domain-dependent operations before migration. The system must be able to connect to a domain controller to restore the Secure Channel.

### Option 1: Test and Repair

Run this PowerShell command on the target system:

```powershell
Test-ComputerSecureChannel -Repair -Credential (Get-Credential)
```

The command should return `True` if successful.

**Verify the repair:**

```powershell
Test-ComputerSecureChannel -Verbose
```

Successful output: `"The Secure Channel between the local computer and the domain is in good condition."`

### Option 2: Reset Machine Password

Alternatively, reset the computer account password:

```powershell
Reset-ComputerMachinePassword -Server <DomainControllerName> -Credential (Get-Credential)
```

Replace `<DomainControllerName>` with your domain controller's name or FQDN (e.g., `DC01` or `dc01.contoso.com`).

---

**Additional Resources:**

- [Microsoft: Secure Channel Explained](https://learn.microsoft.com/en-us/archive/technet-wiki/24644.detailed-concepts-secure-channel-explained)
- [Microsoft: Test-ComputerSecureChannel cmdlet](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/test-computersecurechannel)
