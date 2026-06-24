# Reverting Migration / Failed Migration

Starting with **ADMU v2.11.0**, migrations can be reverted automatically using the GUI or CLI executable. For older versions or advanced troubleshooting scenarios, manual reversion steps are documented below.

## Overview

ADMU migrations can be reverted to restore the original AD user account. This is useful for:

- **Failed migrations** interrupted by antivirus or system issues
- **Testing scenarios** where you need to roll back changes
- **Domain rebinding** when AD credentials need to be restored

When a migration fails, Windows may display an error stating "Can't sign into your account" because it cannot access the NTUSER.DAT file.

Windows profiles are defined in the registry under:
`HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList` when the profileImagePath location for some user SID can not be found, Windows will load a temporary profile. Which will display the error message below:

![Screen Shot 2023-04-19 at 12 09 16 PM](https://user-images.githubusercontent.com/54448601/233162836-178b8006-dc5e-4bae-9150-594db1c73221.png)

In this case, a temporary profile at C:\Users\TEMP is created, and files/changes are lost upon logout. If this is encountered, reversion is necessary to restore the original user profile.

![Screen Shot 2023-04-19 at 12 09 39 PM](https://user-images.githubusercontent.com/54448601/233162949-3186905d-7272-4325-892a-6c5520516e92.png)

---

## Automated Reversion (v2.11.0+)

### Using the GUI

1. Launch the ADMU GUI (`gui_jcadmu.exe`)
2. Navigate to the **Migrated Accounts** tab
3. Select the user profile to revert\
4. Click **Restore Profile**

![Previously Migrated Accounts](images/previouslyMigratedAccounts.png)

The GUI will automatically:

- Restore the original `NTUSER.DAT` and `UsrClass.dat` files from backups
- Preserve migrated files with a `_migrated` suffix
- Update the ProfileImagePath in the registry

Reverting with an off-domain account

1. Launch the ADMU GUI (`gui_jcadmu.exe`)
2. Navigate to the **Migrated Accounts** tab
3. Select the user profile to revert\
4. Click **Restore Profile**
<img width="1010" height="575" alt="image" src="https://github.com/user-attachments/assets/37e3f1c2-7e1c-48f9-b22d-057e3fd25e80" />

**Important:** You must rebind it to the domain before the AD user can log back in.
See the [Rebinding to the Domain](#rebinding-to-the-domain) section below.

### Using the CLI (PowerShell Module)

Use the `Start-Reversion` cmdlet to revert a migration programmatically:

```powershell
# Basic reversion by User SID
Start-Reversion -UserSID "S-1-5-21-123456789-1234567890-123456789-1001"

# Revert with custom profile path
Start-Reversion `
    -UserSID "S-1-5-21-123456789-1234567890-123456789-1001" `
    -TargetProfileImagePath "C:\Users\OriginalUsername"

# Preview changes without executing (dry run)
Start-Reversion `
    -UserSID "S-1-5-21-123456789-1234567890-123456789-1001" `
    -DryRun

# Force reversion without confirmation prompts
Start-Reversion `
    -UserSID "S-1-5-21-123456789-1234567890-123456789-1001" `
    -Force
```

**Parameters:**

- **UserSID** (Required) - Windows Security Identifier of the user to revert
- **TargetProfileImagePath** (Optional) - Specific profile path to restore
- **DryRun** - Preview actions without executing them
- **Force** - Bypass confirmation prompts

For complete parameter documentation, see: [Start-Reversion.md](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU/Docs/Start-Reversion.md)

### What Automated Reversion Does

During automated reversion, ADMU will:

1. **Restore Registry Hives**: Rename backup files to their original names
   - `NTUSER_original_*.DAT` → `NTUSER.DAT`
   - `UsrClass_original_*.dat` → `UsrClass.dat`
2. **Preserve Migrated Files**: Rename migrated files with `_migrated` suffix
   - `NTUSER.DAT` → `NTUSER_migrated.DAT`
   - `UsrClass.dat` → `UsrClass_migrated.dat`
3. **Update Registry**: Restore the ProfileImagePath to the original AD user profile location

---

## Rebinding to the Domain

> **Important:** If the system was unbound from AD during migration, you must rebind it to the domain before the AD user can log back in.

After reverting the migration:

1. **Rebind to Active Directory**:
   - Open **System Properties** → **Computer Name** → **Change**
   - Select **Domain** and enter your domain name
   - Provide domain admin credentials
   - Restart the system

2. **Test AD User Login**: The original AD user should now be able to log in with their AD credentials.

---

## Legacy Manual Reversion (Pre-v2.11.0)

> **Note:** Manual reversion is only required for ADMU versions prior to v2.11.0 or advanced troubleshooting scenarios where automated reversion fails.

## Steps to Manually Revert Migration

To revert a migration (failed or successful) two files must be renamed and one registry key updated. During ADMU Migration, a backup of the original account user hive files are created:

1. C:\Users\UserToMigrate\NTUSER_original_2023-04-19-120351.DAT
2. C:\Users\UserToMigrate\AppData\Local\Microsoft\Windows\UsrClass_original_2023-04-19-120351.dat

This backup step precedes migration steps, if the backup of the original AD user's registry hive isn't made, the ADMU migration will exit before modifying files/ registry. Both of those files represent the registry hive for the original AD User.

### Rename Registry Hive Backup Files

The two backup files must be renamed to their original file names to allow the original AD user to login:

Rename `C:\Users\UserToMigrate\NTUSER.DAT` -> `C:\Users\UserToMigrate\NTUSER_migrated.DAT`
Rename `C:\Users\UserToMigrate\NTUSER_original_2023-04-19-120351.DAT` -> `C:\Users\UserToMigrate\NTUSER.DAT`
Rename `C:\Users\UserToMigrate\AppData\Local\Microsoft\Windows\UsrClass.dat` -> `C:\Users\UserToMigrate\AppData\Local\Microsoft\Windows\UsrClass_migrated.dat`
Rename `C:\Users\UserToMigrate\AppData\Local\Microsoft\Windows\UsrClass_original_2023-04-19-120351.dat` -> `C:\Users\UserToMigrate\AppData\Local\Microsoft\Windows\UsrClass.dat`

In these locations only the backup file should be renamed to NTUSER.DAT & UsrClass.dat which windows will reference with the user logs on.

### Update Windows Registry Profile list

Open Registry Editor as an Admin

Navigate to HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList

Identify the SID of the AD User who was migrated in this screenshot that user's SID is underlined and their ProfileImagePath Circled.
![Screen Shot 2023-04-19 at 3 36 35 PM](https://user-images.githubusercontent.com/54448601/233205767-9c53c61a-ee70-457d-bab5-6595e7b672e1.png)

Change their ProfileImagePath to the original location of the user profile, in this screenshot the ProfileImagePath is updated to C:\Users\ChetAtikns. This was the user's home profile path before ADMU Migration.

![Screen Shot 2023-04-19 at 3 38 31 PM](https://user-images.githubusercontent.com/54448601/233206101-a2f2ff74-1365-4966-881c-83b1589d7f1b.png)

Lastly, update the new local user SID to point to a null location so that the profileImagePaths are not in conflict. In this screenshot the user SID with .bak denotes that the user profile who was signed in as a temporarily profile, their ProfileImagePath was updated to be `C:\Users\null` to ensure it's not in conflict with the AD user.

![Screen Shot 2023-04-19 at 3 39 49 PM](https://user-images.githubusercontent.com/54448601/233206214-5060a7f3-b880-41ee-9ec9-a713942343b5.png)

### If unbound from the domain, rebind

If the system was unbound from AD during migration, bind the system back to AD to allow the AD user to login. See the [Rebinding to the Domain](#rebinding-to-the-domain) section above.

At this point in time, you should be able to login as the AD user using their AD credential set prior to ADMU migration.

![Screen Shot 2023-04-19 at 3 43 26 PM](https://user-images.githubusercontent.com/54448601/233206779-1b684dea-e483-4663-ad7e-854e2f0c63ee.png)

---

## Additional Resources

- **Start-Reversion Documentation**: [Start-Reversion.md](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU/Docs/Start-Reversion.md)
- **PowerShell Module**: [ADMU PowerShell Script](admu-powershell-script)
- **Troubleshooting**: [Troubleshooting Errors](troubleshooting-errors)
