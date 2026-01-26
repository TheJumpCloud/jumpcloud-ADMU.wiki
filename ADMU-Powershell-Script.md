# ADMU PowerShell Module

The ADMU PowerShell module provides cmdlets for migrating and reverting AD/Entra ID users to JumpCloud-managed local accounts. The [latest versions](https://www.powershellgallery.com/packages/JumpCloud.ADMU) are uploaded to the PowerShell Gallery after each release.

> **Note:** While the PowerShell module is fully supported and maintained, the **CLI executable method is recommended** for most remote migration scenarios as it offers easier deployment, better consistency, and simplified troubleshooting. See [Remote Deployments](Invoke-admu-from-jcagent) for CLI executable usage.

## When to Use the PowerShell Module

The PowerShell module is ideal for:

- **Interactive migrations** on individual systems where PowerShell is your preferred interface
- **Legacy workflows** that already use PowerShell-based automation
- **Advanced scripting scenarios** requiring native PowerShell cmdlet integration
- **Environments with strict deployment restrictions** where executables are restricted

For mass remote deployments, consider using the [CLI executable approach](Invoke-admu-from-jcagent) instead.

---

## Installation

### Install from PowerShell Gallery

```powershell
Install-Module -Name JumpCloud.ADMU
```

### Manual Installation

Download the latest source code from the [ADMU Releases](https://github.com/TheJumpCloud/jumpcloud-ADMU/releases) page:

1. Download and unzip the release file
2. Unblock the downloaded files: `Get-ChildItem -Recurse | Unblock-File`
3. Import the module:

```powershell
Import-Module "C:\Path\To\jumpcloud-ADMU\jumpcloud-ADMU\Powershell\JumpCloud.ADMU.psd1"
```

---

## Available Cmdlets

### Start-Migration

Migrates an AD or Entra ID domain user to a local user account managed by JumpCloud.

### Start-Reversion

Reverts a previously migrated user by restoring original registry files from backups.

---

## Start-Migration Examples

### Example 1: Full Migration with Agent Installation

```powershell
Start-Migration `
    -SelectedUserName 'DOMAIN\bobfay' `
    -JumpCloudUserName 'bob.fay' `
    -TempPassword 'Temp123!Temp123!' `
    -LeaveDomain $true `
    -ForceReboot $true `
    -InstallJCAgent $true `
    -JumpCloudConnectKey 'your-connect-key' `
    -AutobindJCUser $true `
    -JumpCloudAPIKey 'your-api-key'
```

This example:

- Migrates domain user `DOMAIN\bobfay` to local user `bob.fay`
- Installs the JumpCloud agent
- Binds the JumpCloud user `bob.fay` to the system
- Leaves the domain and forces a reboot

### Example 2: Migration Without Domain Unbinding

```powershell
Start-Migration `
    -SelectedUserName 'DOMAIN\bobfay' `
    -JumpCloudUserName 'bob.fay' `
    -TempPassword 'Temp123!Temp123!' `
    -LeaveDomain $false `
    -ForceReboot $false `
    -InstallJCAgent $false
```

This example:

- Migrates the user to a local account
- Keeps the system on the domain (for testing parallel accounts)
- Does not install the JumpCloud agent
- Does not reboot

### Example 3: Migration with Admin Binding and MDM Removal

```powershell
Start-Migration `
    -SelectedUserName 'AZUREAD\jsmith' `
    -JumpCloudUserName 'john.smith' `
    -TempPassword 'Temp123!Temp123!' `
    -LeaveDomain $true `
    -removeMDM $true `
    -ForceReboot $true `
    -InstallJCAgent $true `
    -JumpCloudConnectKey 'your-connect-key' `
    -AutobindJCUser $true `
    -BindAsAdmin $true `
    -PrimaryUser $true `
    -JumpCloudAPIKey 'your-api-key'
```

This example:

- Migrates Entra ID user `AZUREAD\jsmith` to local user `john.smith`
- Removes Intune MDM enrollment
- Leaves the domain
- Binds the user as a local administrator
- Sets the user as the primary system user in JumpCloud

---

## Start-Migration Parameters

For complete parameter documentation, see: [Start-Migration.md](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU/Docs/Start-Migration.md)

### Required Parameters

| Parameter           | Type   | Description                                               |
| ------------------- | ------ | --------------------------------------------------------- |
| `SelectedUserName`  | String | Domain user to migrate (format: `DOMAIN\username` or SID) |
| `JumpCloudUserName` | String | New local username (should match JumpCloud user)          |
| `TempPassword`      | String | Temporary password for the new local account              |

### Optional Parameters

| Parameter                 | Type    | Default  | Description                                                              |
| ------------------------- | ------- | -------- | ------------------------------------------------------------------------ |
| `LeaveDomain`             | Boolean | -        | Unbind system from AD/Entra ID domain                                    |
| `ForceReboot`             | Boolean | -        | Force system reboot after migration                                      |
| `InstallJCAgent`          | Boolean | -        | Install JumpCloud agent (requires `JumpCloudConnectKey`)                 |
| `JumpCloudConnectKey`     | String  | -        | System Connect Key (required if installing agent)                        |
| `AutobindJCUser`          | Boolean | -        | Automatically bind JumpCloud user to system (requires `JumpCloudAPIKey`) |
| `JumpCloudAPIKey`         | String  | -        | Admin API key for user binding                                           |
| `JumpCloudOrgID`          | String  | -        | Organization ID (required for MSP API keys)                              |
| `BindAsAdmin`             | Boolean | `$false` | Bind user as local administrator                                         |
| `PrimaryUser`             | Boolean | `$false` | Set user as primary system user in JumpCloud                             |
| `removeMDM`               | Boolean | -        | Remove MDM enrollment (requires `LeaveDomain = $true`)                   |
| `UpdateHomePath`          | Boolean | -        | Rename home directory to match new username                              |
| `SetDefaultWindowsUser`   | Boolean | `$true`  | Set migrated user as default Windows login                               |
| `ReportStatus`            | Boolean | `$false` | Report migration status to system description field                      |
| `ValidateUserShellFolder` | Boolean | -        | Validate user shell folders aren't redirected (e.g., network shares)     |
| `AdminDebug`              | Boolean | -        | Display verbose migration messages                                       |

---

## Start-Reversion Examples

The `Start-Reversion` cmdlet rolls back a migration by restoring original registry files from backups.

### Example 1: Revert by User SID

```powershell
Start-Reversion -UserSID "S-1-5-21-123456789-1234567890-123456789-1001"
```

### Example 2: Revert with Specific Profile Path

```powershell
Start-Reversion `
    -UserSID "S-1-5-21-123456789-1234567890-123456789-1001" `
    -TargetProfileImagePath "C:\Users\bob.fay"
```

### Example 3: Dry Run (Preview Changes)

```powershell
Start-Reversion `
    -UserSID "S-1-5-21-123456789-1234567890-123456789-1001" `
    -DryRun
```

Shows what would be reverted without making actual changes.

### Example 4: Force Reversion Without Confirmation

```powershell
Start-Reversion `
    -UserSID "S-1-5-21-123456789-1234567890-123456789-1001" `
    -Force
```

---

## Start-Reversion Parameters

For complete parameter documentation, see: [Start-Reversion.md](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU/Docs/Start-Reversion.md)

| Parameter                | Type   | Required | Description                                                            |
| ------------------------ | ------ | -------- | ---------------------------------------------------------------------- |
| `UserSID`                | String | **Yes**  | Windows Security Identifier (SID) of the user to revert                |
| `TargetProfileImagePath` | String | No       | Specific profile path to revert (uses registry value if not specified) |
| `DryRun`                 | Switch | No       | Preview actions without executing them                                 |
| `Force`                  | Switch | No       | Bypass confirmation prompts                                            |
| `WhatIf`                 | Switch | No       | Shows what would happen without running the cmdlet                     |
| `Confirm`                | Switch | No       | Prompts for confirmation before running                                |

---

## Additional Resources

- **Parameter Documentation**: [Start-Migration.md](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU/Docs/Start-Migration.md) | [Start-Reversion.md](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU/Docs/Start-Reversion.md)
- **Remote Deployment Guide**: [Invoke ADMU from JC Agent](Invoke-admu-from-jcagent)
- **Known Limitations**: [Limitations of User Account Conversion](Limitations-of-User-Account-Conversion)
- **Troubleshooting**: [Troubleshooting Errors](Troubleshooting-errors)
