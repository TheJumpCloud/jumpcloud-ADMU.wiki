# ADMU GUI - Interactive Migration Tool

## Overview

The ADMU GUI provides an intuitive, point-and-click interface for migrating Active Directory and Entra ID user accounts to JumpCloud-managed local accounts. The graphical interface is ideal for single-system migrations, testing scenarios, or administrators who prefer visual feedback during the migration process.

**Download:** Get the latest `gui_jcadmu.exe` from the [GitHub releases page](https://github.com/TheJumpCloud/jumpcloud-ADMU/releases)

**Requirements:**

- Must be run with Administrator privileges
- Windows 8.1, 10, 11

---

## Getting Started

### Launching the GUI

1. Download `gui_jcadmu.exe` from the releases page
2. Run the executable by double-clicking it, UAC prompt will appear and request elevated administrator permission to run.

> **Note:** The GUI must run with administrator privileges to modify user accounts and system settings.

---

## GUI Interface Overview

![MSP Organization Selection](images/ADMU_GUI.png)

The ADMU GUI is organized into four sections:

### 1. **System Information Panel** (Top Left)

Displays current system details:

- **Computer Name** - The Windows hostname
- **Domain Name** - Active Directory domain (or N/A if not domain-joined)
- **NetBios Name** - Domain NetBios identifier
- **Entra ID Joined** - Shows if the system is Entra ID joined
- **Tenant Name** - Entra ID tenant name

### 2. **Account Selection Panel** (Top Right)

This panel has two tabs to show available accounts and those that have been migrated. The "System Accounts" tab lists accounts available for migration, while the "Migrated Accounts" tab shows accounts that have already been migrated. Migrated accounts can be reverted back to AD/Entra ID from the "Migrated Accounts" tab as of version [v2.11.0](https://github.com/TheJumpCloud/jumpcloud-ADMU/releases/tag/v2.11.0) and later.

#### **System Accounts Tab**

Lists all domain and Entra ID accounts available for migration with the following columns:

- **System Account** - Username or SID of the account
  - Domain accounts: `DOMAIN\username`
  - Entra ID accounts: `AzureAD\username`
  - Broken secure channel: `S-1-5-21-...` (SID displayed)
- **Last Login** - Timestamp of the account's last successful login
- **Currently Active** - Indicates if the account is currently logged in (must be False to migrate)
- **Local Admin** - Shows if the account has administrator privileges
- **Local Path** - File system path to the user's profile directory (e.g., `C:\Users\username`). This helps identify accounts, especially when SIDs are displayed.

> **Important:** You cannot migrate an account that is currently active/logged in. The user must be logged out before migration.

#### **Migrated Accounts Tab**

Shows previously migrated accounts with their migration history. This allows you to:

- View which accounts have already been migrated
- See when migrations occurred
- Re-run migrations if needed (available in version [v2.11.0](https://github.com/TheJumpCloud/jumpcloud-ADMU/releases/tag/v2.11.0) and later)

### 3. **System Migration Options Panel** (Bottom Left)

Configurable options that control the migration behavior and post-migration system state.

### 4. **Account Migration Information Panel** (Bottom Right)

Fields for specifying the new local account name, and temporary password.

---

## Selecting an Account to Migrate

### Understanding Account Display

**Healthy Secure Channel:**
When a system has a healthy connection to its domain controller, accounts display with their friendly names:

```
JCDOMAIN\john.smith
AzureAD\jane.doe
```

**Broken Secure Channel:**
If the system cannot communicate with the domain controller (common for systems disconnected from the network for 30+ days), accounts may display as [Security Identifiers (SIDs)](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-identifiers):

```
S-1-5-21-1234567890-1234567890-1234567890-1001
```

**Identifying Users with Broken Secure Channel:**
Use the **Local Path** column to identify which account the SID represents. For example:

- SID: `S-1-5-21-...` → Local Path: `C:\Users\john.smith` indicates this is john.smith's account

> **Note:** The ADMU can migrate accounts even with a broken secure channel. Repairing the secure channel is not required. See [Computer Account Secure Channel](Computer-Account-Secure-Channel) for details.

### Account Selection Criteria

An account is eligible for migration when:

- ✅ **Currently Active** is `False` (user is logged out)
- ✅ The account is not already migrated
- ✅ The account has a valid profile path

The GUI will highlight or filter accounts based on these criteria.

---

## System Migration Options

These checkboxes control what happens during and after the migration process.

### Install JCAgent

**When to enable:** When the JumpCloud agent is not yet installed on the system

**What it does:**

- Downloads and installs the latest JumpCloud agent
- Registers the system with your JumpCloud organization
- Enables cloud-based management of the device

**Required field:** [JumpCloud Connect Key](#jumpcloud-connect-key) must be provided

**Best Practice:** Enable this for systems that don't already have the agent installed. If the agent is already installed, leave this unchecked.

---

### Autobind JC User

**When to enable:** When you want to automatically associate the migrated local account with a JumpCloud user

**What it does:**

- Binds the newly created local account to the specified JumpCloud user
- Enables the user to authenticate with their JumpCloud password
- Syncs password changes from JumpCloud to the local account
- Validates that the JumpCloud username exists in your organization

**Required field:** [JumpCloud API Key](#jumpcloud-api-key) must be provided, the JumpCloud Agent must be installed to complete the binding

**Best Practice:** Enable this unless you're testing or have a specific reason to manually bind users later.

> **Important:** The Local Account Username must exactly match the JumpCloud username (case-sensitive). The GUI tool will perform a validation check against JumpCloud to ensure the user exists when clicking "Migrate Profile".

---

### Leave Domain

**When to enable:** When you want to remove the system from its Active Directory or Entra ID domain

**What it does:**

- Unbinds the system from Active Directory or Entra ID
- Converts the system to a workgroup-joined device
- Allows the JumpCloud agent to fully manage the system
- Required for complete migration to JumpCloud management

**Best Practice:** Enable this for complete migrations. Combine with Force Reboot to ensure Windows properly updates the login screen. While testing, you may leave this unchecked to retain domain membership and validate migration without binding.

---

### Force Reboot

**When to enable:** When Leave Domain is enabled or you want to ensure changes take effect immediately

**What it does:**

- Automatically reboots the system after successful migration
- Ensures domain unbinding is fully processed
- Updates the Windows login screen with the new local account

**Best Practice:** Enable when using Leave Domain. The system must reboot to fully remove domain bindings and update the login interface.

---

### Remove MDM

**When to enable:** When the device is enrolled in Microsoft Intune or another MDM solution

**What it does:**

- Removes the device from Microsoft Intune management
- Clears MDM enrollment certificates and policies
- Allows JumpCloud MDM to manage the device instead

**Best Practice:** Enable this for devices migrating from Intune or other Microsoft MDM solutions to prevent management conflicts.

---

### Bind As Admin

**When to enable:** When the migrated user should have local administrator privileges

**What it does:**

- Adds the JumpCloud user to the local Administrators group
- Grants the user full administrative rights on the system
- Applied during the JumpCloud user binding process

**Required:** Autobind JC User must be enabled

**Best Practice:** Use sparingly and only for users who require administrative access. Most users should operate with standard user privileges.

---

### Primary User

**When to enable:** When you want to designate this user as the primary user of the device

**What it does:**

- Assigns the migrated user as the [JumpCloud Primary User](https://jumpcloud.com/support/admin-portal-devices-list#users-tab) for the system

**Required:** Autobind JC User must be enabled/ JumpCloud Agent must be installed

**Best Practice:** Enable this setting if only one user will primarily use the device. This designates a device's owner in JumpCloud and can be used for group automation.

---

## JumpCloud Credentials

### JumpCloud Connect Key

**What it is:** The [Connect Key identifier](https://jumpcloud.com/support/changes-to-connect-keys) that registers systems with your JumpCloud organization

**Where to find it:**

1. Log into the [JumpCloud Admin Console](https://console.jumpcloud.com)
2. Navigate to **Systems** → **Add System**
3. Copy the Connect Key from the installation command

**Format:** Base64-encoded string

**Required when:** The "Install JCAgent" checkbox is enabled

📚 [Learn more about Connect Keys](https://support.jumpcloud.com/support/s/article/agent-deployment1)

---

### JumpCloud API Key

**What it is:** An authentication token that allows the ADMU to communicate with JumpCloud APIs

**Where to find it:**

1. Log into the [JumpCloud Admin Console](https://console.jumpcloud.com)
2. In the bottom left, click your account name and select **My API Key**.
3. If you haven't generated an API key yet, you'll have the option to **Generate New API Key**.
4. You'll receive an API key, it has the prefix 'jca\_' before it to help you search for it easier.

> **Important:** API Keys are only displayed at the time they’re created. Make sure to store it in a secure place, like [JumpCloud’s Password Manager](https://jumpcloud.com/support/get-started-jumpcloud-password-manager) so you can access it when you need it.

**Required when:** The "Autobind JC User" checkbox is enabled

**Permissions required:** Read/Write access to Devices and Users APIs. At a minimum this API key must be generated from a "manager" role or higher. See [Admin Portal Roles](https://jumpcloud.com/support/admin-portal-roles) for more information

**Multi-Tenant Support:** If you enter an MSP Administrator API Key, the GUI will prompt you to select the appropriate organization:

![MSP Organization Selection](images/mtp_selection.png)

📚 [Learn more about API Keys](https://jumpcloud.com/support/jumpcloud-apis)

**Organization Name Display:**
The GUI displays the current connection status:

- Before entering API Key: `Not Currently Connected To A JumpCloud Organization`
- After entering valid API Key: Shows your organization name (e.g., `SA JumpCloud`)

---

## Account Migration Information

These fields define the new local account that will be created during migration.

### Local Account Username

**Purpose:** The username for the newly created local account

**Requirements:**

- Must match a JumpCloud username (case-sensitive) if using Autobind JC User
- Cannot already exist as a local account on the system
- Should follow standard Windows username conventions

**Validation:**

- ✅ **Green checkmark** - Username is valid and available
- ❌ **Red X** - Username already exists or is invalid
- 🔍 **Real-time JumpCloud validation** - If API Key is provided, the GUI checks if the username exists in JumpCloud

![Username Validation](./images/test-jumpcloudusername.png)

---

### Local Account Password

**Purpose:** Temporary password for the newly created local account

**Requirements:**

- Must meet Windows password complexity requirements
- Minimum length varies by system policy (typically 8+ characters)

**Important Notes:**

- If **Autobind JC User** is enabled, the user will log in with their JumpCloud password, not this temporary password
- If **Autobind JC User** is NOT enabled, the user must use this temporary password for login until the account becomes managed through JumpCloud.

**Best Practice:** Use a strong, random temporary password even when using Autobind JC User for security compliance.

---

## Running a Migration

### Pre-Migration Checklist

Before clicking "Migrate Profile", ensure:

1. ✅ Target account is **not currently logged in** (Currently Active = False)
2. ✅ You've selected the correct account to migrate
3. ✅ Local Account Username matches the intended JumpCloud user (if using Autobind)
4. ✅ JumpCloud Connect Key is entered (if installing agent)
5. ✅ JumpCloud API Key is entered (if autobind is enabled)
6. ✅ All desired migration options are checked

### Validation Indicators

The GUI provides real-time validation feedback:

- **Info Icons (ℹ️)** - Hover over these icons next to field labels for helpful tooltips
- **Green Checkmarks (✓)** - Field is valid and meets requirements
- **Red X Icons (❌)** - Field has errors that must be corrected

The **"Migrate Profile"** button remains disabled until all validations pass.

![Valid Migration Options](images/validMigrationOptions.png)

### Starting the Migration

1. **Review all settings** - Double-check your configuration
2. **Click "Migrate Profile"** - The migration process begins
3. **Monitor progress** - A progress window displays migration steps
4. **Wait for completion** - Do not interrupt the process

**Migration Steps:**
The tool performs these actions in this general sequence:

1. Creates backup of user registry hives
2. Creates new local user account
3. Installs JumpCloud agent (if selected)
4. Copies and merges user profile data
5. Sets file system permissions
6. Re-registers UWP applications
7. Binds JumpCloud user (if selected)
8. Removes from domain (if selected)
9. Removes MDM (if selected)
10. Reboots system (if selected)

### Post-Migration

**If Force Reboot is enabled:**

- The system will automatically restart
- User can log in with their JumpCloud password (if Autobind was used)

**If Force Reboot is disabled:**

- Migration completes in the current session
- A reboot is recommended to finalize changes (especially if Leave Domain was used)

**Verify Success:**

1. Check the migration logs at `C:\Windows\Temp\jcadmu.log`
2. Verify the new local account appears in Windows
3. Test login with the JumpCloud password (if Autobind was used)
4. Confirm the system appears in JumpCloud Console (if agent was installed)

### Viewing Migration Logs

After migration completes, the GUI displays a "View Log" button:

![View Log After Migration](images/viewLogAfterMigration.png)

Clicking this opens the full migration log at `C:\Windows\Temp\jcadmu.log`, which contains:

- Detailed step-by-step progress
- Any errors or warnings encountered
- Timestamps for each operation
- Registry and file system changes

📚 [Learn more about logging](Logging)

---

## Viewing Migrated Accounts

The **Migrated Accounts** tab (available in version v2.11.0) provides a history of previously migrated accounts:

![Previously Migrated Accounts](images/previouslyMigratedAccounts.png)

**Features:**

- View all previously migrated accounts on this system
- Option to revert migrations back to AD/Entra ID accounts

---

## Troubleshooting

### "Migrate Profile" Button is Disabled

**Cause:** One or more validation checks have failed

**Solution:**

1. Look for red X icons (❌) next to fields
2. Hover over info icons (ℹ️) for guidance
3. Ensure all required fields are filled
4. Verify API/Connect Keys
5. Check that the selected account is not currently active

### "User Not Found in JumpCloud" Error

**Cause:** The Local Account Username doesn't exist in your JumpCloud organization

**Solution:**

1. Create the user in JumpCloud Console first
2. Ensure the username matches exactly (case-sensitive)
3. Verify you've entered the correct API Key
4. For MSP environments, ensure you've selected the correct organization

### Account Shows as SID Instead of Username

**Cause:** The system has a broken secure channel with the domain controller

**Solution:**

- This is expected if a device hasn't communicated with the domain controller recently and doesn't prevent migration
- Use the **Local Path** column to identify the user
- Migration will proceed normally
- See [Computer Account Secure Channel](Computer-Account-Secure-Channel) for details

### Agent Installation Fails

**Cause:** Invalid Connect Key or network connectivity issues

**Solution:**

1. Verify the Connect Key is
2. Check internet connectivity
3. Validate system meets the [JumpCloud Agent Networking and Port Requirements](https://jumpcloud.com/support/agent-networking-and-port-requirements)
4. Review logs at `C:\Windows\Temp\jcadmu.log`

---

## Best Practices

✅ **Always test first** - Migrate a test account before production users

✅ **Document your settings** - Keep a record of which options you're using for consistency

✅ **Enable Autobind** - Simplifies user experience by eliminating the temporary password

✅ **Use Force Reboot with Leave Domain** - Ensures proper domain unbinding

✅ **Review logs** - Check migration logs after completion to verify success

✅ **Communicate with users** - Inform users before migration, especially if their password will change

✅ **Have a rollback plan** - Know how to revert if issues occur (see [Revert ADMU Migration](Revert-ADMU-Migration))

---

## Next Steps

- 📖 [Understanding Profile Conversion](Convert-Profile) - Deep dive into how migration works
- 🚀 [Remote Migration with CLI](Invoke-admu-from-jcagent) - Scale to multiple systems
- ⚠️ [Known Limitations](Limitations-of-User-Account-Conversion) - Important constraints to understand
- 🔧 [Troubleshooting Errors](Troubleshooting-errors) - Common issues and solutions
- 📝 [Migration Logs](Logging) - Understanding log output
