# Leaving Entra ID Domains

When migrating Entra ID (formerly Azure AD) users, ADMU can automatically unbind systems from the Entra ID domain during migration.

## Automatic Domain Leaving (Current Behavior)

**As of ADMU v2.2.0+** (including the current v2.12.1), ADMU automatically invokes `dsregcmd.exe /leave` as the NT AUTHORITY\SYSTEM account when the `LeaveDomain` parameter is enabled. This works correctly with:

- **GUI**: Enable the "Leave Domain" checkbox
- **CLI/PowerShell**: Use `-LeaveDomain $true` parameter

ADMU runs with NT AUTHORITY\SYSTEM privileges, which provides the necessary authority to unbind from Entra ID domains automatically.

### Using the LeaveDomain Parameter

**GUI Example:**

Check the "Leave Domain" option during migration configuration.

**PowerShell Example:**

```powershell
Start-Migration `
    -SelectedUserName 'AZUREAD\jsmith' `
    -JumpCloudUserName 'john.smith' `
    -TempPassword 'Temp123!Temp123!' `
    -LeaveDomain $true `
    -ForceReboot $true
```

For complete parameter documentation, see: [Start-Migration.md](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU/Docs/Start-Migration.md)

---

## Verifying Entra ID Status

If a system is Entra ID bound, it will display the domain connection in **Settings** > **Accounts** > **Access work or school**:

![azuread bound system](./images/azureAD_bound.png)

---

## Manual Domain Leaving (Troubleshooting)

In rare cases where automatic domain leaving fails or you need to manually unbind a system, use one of the following methods:

### Method 1: Windows Settings UI

To manually unbind a system from Entra ID:

1. Open **Settings** on the local system
2. Navigate to **Accounts** > **Access work or school**
3. Select the Entra ID connection
4. Click **Disconnect**
5. Follow the on-screen prompts to complete disconnection
6. Restart the system

### Method 2: JumpCloud Commands (Remote)

Windows Commands in the JumpCloud console run as NT AUTHORITY\SYSTEM by default, providing the necessary authority to remotely leave Entra ID domains.

**Create a JumpCloud Command:**

- **Name**: Leave Entra ID Domain
- **Type**: Windows
- **Windows PowerShell**: Enabled (checked)
- **Command**:
  ```powershell
  dsregcmd.exe /leave
  ```

**To execute:**

1. Assign the command to target systems currently bound to Entra ID
2. Run the command
3. Restart the system to complete the unbinding process

![leave the domain command](./images/leave_domain.png)

### Method 3: Command Line (Local)

Run this command from an elevated (administrator) PowerShell session:

```powershell
dsregcmd.exe /leave
```

Restart the system after running the command.

---

## Additional Resources

- **Migration Parameters**: [Start-Migration Documentation](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU/Docs/Start-Migration.md)
- **PowerShell Module**: [ADMU PowerShell Script](ADMU-Powershell-Script)
- **Remote Deployments**: [Invoke ADMU from JC Agent](Invoke-admu-from-jcagent)
- **Troubleshooting**: [Troubleshooting Errors](Troubleshooting-errors)
