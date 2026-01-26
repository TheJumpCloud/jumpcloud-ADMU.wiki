ADMU logs all migration activity to `C:\Windows\Temp\jcAdmu.log`. The log file contains detailed information about the migration process, including configuration parameters, system details, and step-by-step progress. The GUI includes a **View Log** button that opens the log file after migration completes.

![alt text](images/viewLogAfterMigration.png)

## Understanding the ADMU Log

Below is a sample log from migrating AzureAD user `GeorgeCostanza` to local user `George`. The log has been condensed to show the most relevant sections for administrators.

> **Note:** The actual log file contains additional verbose details useful for advanced troubleshooting. This sample highlights the key sections you should review when validating a migration.

### Sample Migration Log

```
[2026-01-23 16:13:33] [INFO] ================= Migration Start ==================
[2026-01-23 16:13:34] [INFO] ADMU Version: v2.12.1
[2026-01-23 16:13:34] [INFO] Log Location: C:\Windows\Temp\jcAdmu.log

## MIGRATION CONFIGURATION
## This section shows which options were selected and validates your settings

[2026-01-23 16:13:34] [INFO] Parameter Input:
[2026-01-23 16:13:34] [INFO] Parameter: InstallJCAgent = False
[2026-01-23 16:13:34] [INFO] Parameter: AutoBindJCUser = False
[2026-01-23 16:13:34] [INFO] Parameter: BindAsAdmin = False
[2026-01-23 16:13:34] [INFO] Parameter: LeaveDomain = False
[2026-01-23 16:13:34] [INFO] Parameter: PrimaryUser = False
[2026-01-23 16:13:34] [INFO] Parameter: removeMDM = False
[2026-01-23 16:13:34] [INFO] Parameter: ForceReboot = False
[2026-01-23 16:13:34] [INFO] Parameter: SelectedUserName = AzureAD\GeorgeCostanza
[2026-01-23 16:13:34] [INFO] Parameter: JumpCloudUserName = George
[2026-01-23 16:13:34] [INFO] Parameter: TempPassword = <hidden>
[2026-01-23 16:13:34] [INFO] Parameter: JumpCloudConnectKey = <hidden>
[2026-01-23 16:13:34] [INFO] Parameter: JumpCloudAPIKey = <hidden>
[2026-01-23 16:13:34] [INFO] Parameter: JumpCloudOrgID = <hidden>

## SYSTEM INFORMATION
## Verify the OS version and domain status

[2026-01-23 16:13:34] [INFO] System Information:
[2026-01-23 16:13:34] [INFO] OSName: Microsoft Windows 11 Pro
[2026-01-23 16:13:34] [INFO] OSVersion: 10.0.26200
[2026-01-23 16:13:34] [INFO] OSBuildNumber: 26200
[2026-01-23 16:13:34] [INFO] OSEdition: Professional
[2026-01-23 16:13:34] [INFO] JOEWORKMANE24F is currently Domain joined to WORKGROUP NetBiosName is WORKGROUP

## ACCOUNT INFORMATION
## Confirms source and target accounts with their Security Identifiers (SIDs)

[2026-01-23 16:13:36] [INFO] ================ Migration Details =================
[2026-01-23 16:13:36] [INFO] Source Account To Migrate From: AzureAD\GeorgeCostanza
[2026-01-23 16:13:36] [INFO] Target Account To Migrate To: George
[2026-01-23 16:13:40] [INFO] Target User SID: S-1-5-21-3702388936-1108443347-3360745512-1034
[2026-01-23 16:13:40] [INFO] Source User SID: S-1-12-1-1616384916-1297768490-51239584-3993624739
[2026-01-23 16:13:40] [INFO] Target User Profile Path: C:\Users\George
[2026-01-23 16:13:40] [INFO] Source User Profile Path: C:\Users\GeorgeCostanza

## PROFILE BACKUP
## ADMU creates backup files before making changes

[2026-01-23 16:13:36] [INFO] =========== Backup Source User Registry ============
[2026-01-23 16:13:37] [INFO] [Backup-ProfileImageACL] Backup file will be saved as: "C:\Users\GeorgeCostanza\AppData\Local\JumpCloudADMU\S-1-12-1-1616384916-1297768490-51239584-3993624739_permission_backup_20260123-1613"

## USER CREATION
## Creates the new local Windows user account

[2026-01-23 16:13:39] [INFO] =============== Creating Local User ================
[2026-01-23 16:13:39] [INFO] Creating New Local User JOEWORKMANE24F\George

## REGISTRY MIGRATION
## Copies user registry hives (NTUSER.DAT and UsrClass.dat) from source to target

[2026-01-23 16:13:44] [INFO] ====== Copying User Registry Source to Target ======
[2026-01-23 16:13:44] [INFO] Copy Profile: C:\Users\George/NTUSER.DAT.BAK To: C:\Users\GeorgeCostanza/NTUSER.DAT.BAK
[2026-01-23 16:13:45] [INFO] Copy Profile: C:\Users\George\AppData\Local\Microsoft\Windows\UsrClass.dat To: C:\Users\GeorgeCostanza\AppData\Local\Microsoft\Windows\UsrClass.dat

## FILE PERMISSIONS
## Updates NTFS permissions so the new local user can access the profile

[2026-01-23 16:13:50] [INFO] Setting immediate-level permissions. Recursive permissions will be set on first user login.
[2026-01-23 16:13:55] [INFO] Set-RegPermission (immediate level) completed in 5.3688472 seconds.
[2026-01-23 16:13:56] [INFO] Created scheduled task 'ADMU-SetPermissions-S-1-5-21-3702388936-1108443347-3360745512-1034' with parameters for deferred permissions

## UWP APP RE-REGISTRATION
## Prepares Windows Store apps to work with the new local user

[2026-01-23 16:13:56] [INFO] Updating UWP Apps for target user
[2026-01-23 16:13:57] [VERBOSE] [Set-AppxManifestFile] appXManifest written: 01/23/2026 16:13:57, size: 18kb

## MIGRATION COMPLETE
## Summary confirms successful migration

[2026-01-23 16:14:00] [INFO] ================ Migration Summary =================
[2026-01-23 16:14:00] [INFO] Script finished successfully; Log file location: C:\Windows\Temp\jcAdmu.log
[2026-01-23 16:14:00] [INFO] User AzureAD\GeorgeCostanza was migrated to George
[2026-01-23 16:14:00] [INFO] Please login as George to complete the migration and initialize the windows built in app setup.
[2026-01-23 16:14:00] [INFO] ==================================================
```

## Key Sections to Review

When reviewing ADMU logs, focus on these critical areas:

### 1. **Migration Configuration**

- Verify all parameters match your intended settings
- Check that JumpCloud credentials are present (shown as `<hidden>`)
- Confirm source and target usernames are correct

### 2. **System Information**

- Ensure the OS version is supported (Windows 8.1+, Server 2012 R2+)
- Verify domain status matches expectations

### 3. **Account Details**

- Confirm source and target SIDs are different (indicates new account was created)
- Verify profile paths are correct

### 4. **Backup Confirmation**

- Check that backup files were created successfully
- Note the backup location for potential rollback scenarios

### 5. **Registry Migration**

- Look for successful registry copy operations
- Verify both NTUSER.DAT and UsrClass.dat were processed

### 6. **Permission Updates**

- Confirm immediate permissions were set
- Verify scheduled task was created for deferred recursive permissions

### 7. **Migration Summary**

- Most important: Look for "Script finished successfully"
- Confirms which user to log in as to complete the migration

---

## First Login - Post-Migration Tasks

After the initial migration completes, **the migrated user must log in** to complete two critical post-migration tasks:

### 1. UWP Application Re-Registration

When the migrated user logs in for the first time, Windows is instructed to automatically launch the `uwp_jcadmu.exe` (downloaded during migration). This process re-registers all Windows Store (UWP) applications for the new local user account, ensuring apps like Settings, Calculator, Microsoft Store, and other built-in Windows apps function properly. This step will show a fullscreen prompt displaying progress. During this process, a separate log file is written to the user's home directory at `C:\Users\<MigratedUser>\AppData\Local\JumpCloudADMU\log.txt`.

#### UWP Re-Registration Log Sample

The following log shows the UWP app re-registration process:

```
## UWP APPLICATION RE-REGISTRATION
## Runs on first login via uwp_jcadmu.exe to restore Windows Store apps

[2026-01-23 16:33:43] [INFO] ================== Begin UWP App ===================
[2026-01-23 16:33:43] [INFO] There are 204 appx to be registered
[2026-01-23 16:33:43] [INFO] There are 144 file type associations to be registered
[2026-01-23 16:33:43] [INFO] There are 13 protocol type associations to be registered

## APP REGISTRATION COMPLETE
## All UWP applications have been registered for the new local user

[2026-01-23 16:34:50] [INFO] Appx Package Registration Complete. 204/204 apps registered successfully
[2026-01-23 16:34:51] [INFO] AppX job completed successfully.

## FILE ASSOCIATIONS RESTORED
## Default app associations from the domain account are applied to local account

[2026-01-23 16:35:03] [INFO] 144/144 file type associations registered successfully.
[2026-01-23 16:35:03] [INFO] 11/13 protocol type associations registered successfully.
[2026-01-23 16:35:03] [INFO] =================== End UWP App ====================
```

**Key indicators of successful UWP re-registration:**

- All appx packages registered (e.g., 204/204)
- File type associations restored (e.g., 144/144)
- Most protocol associations restored (e.g., 11/13 - some may fail due to Windows limitations)

### 2. Recursive Permission Assignment

During the migration, ADMU sets immediate-level permissions quickly to avoid delays. A scheduled task is created to complete the full recursive permission assignment in the background. This task runs automatically when the migrated user logs in and writes to the same `C:\Windows\Temp\jcadmu.log` log file.

### Post-Migration Task Log Sample

The following log entries show the scheduled task completing recursive NTFS permissions for the migrated user's profile:

```
## POST-MIGRATION PERMISSION TASK
## This scheduled task runs on first login to complete recursive permissions

[2026-01-23 16:33:43] [INFO] ========== Begin Post-Migration NTFS Task ==========
[2026-01-23 16:33:43] [INFO] Running in permission-setting mode
[2026-01-23 16:33:43] [INFO] Setting recursive permissions for profile: C:\Users\GeorgeCostanza
[2026-01-23 16:33:43] [INFO] Source SID: S-1-12-1-1616384916-1297768490-51239584-3993624739
[2026-01-23 16:33:43] [INFO] Target SID: S-1-5-21-3702388936-1108443347-3360745512-1034
[2026-01-23 16:33:43] [INFO] Starting recursive permission migration from AzureAD\GeorgeCostanza to JOEWORKMANE24F\George on path: C:\Users\GeorgeCostanza
[2026-01-23 16:33:44] [INFO] Granting recursive permissions to: JOEWORKMANE24F\George

## EXPECTED ACCESS DENIED WARNINGS
## These junction points/symbolic links are expected to fail and can be safely ignored

[2026-01-23 16:34:13] [INFO]   icacls grant output: C:\Users\GeorgeCostanza\AppData\Local\Application Data\*: Access is denied.
[2026-01-23 16:34:13] [INFO]   icacls grant output: C:\Users\GeorgeCostanza\AppData\Local\History\*: Access is denied.
[2026-01-23 16:34:13] [INFO]   icacls grant output: C:\Users\GeorgeCostanza\Local Settings\*: Access is denied.
[2026-01-23 16:34:13] [INFO]   icacls grant output: C:\Users\GeorgeCostanza\My Documents\*: Access is denied.
[2026-01-23 16:34:13] [INFO]   icacls grant output: Successfully processed 27796 files; Failed processing 18 files

## TASK COMPLETION
## Confirms permissions were set and scheduled task was removed

[2026-01-23 16:34:13] [INFO] Successfully granted recursive permissions to JOEWORKMANE24F\George
[2026-01-23 16:34:17] [INFO] Successfully set recursive owner to JOEWORKMANE24F\George
[2026-01-23 16:34:17] [INFO] Recursive permission migration completed for path: C:\Users\GeorgeCostanza
[2026-01-23 16:34:18] [INFO] Set-RegPermission (recursive level) completed in 34.25693 seconds.
[2026-01-23 16:34:18] [INFO] Permission migration completed successfully
[2026-01-23 16:34:21] [INFO] Successfully deleted scheduled task: ADMU-SetPermissions-S-1-5-21-3702388936-1108443347-3360745512-1034
[2026-01-23 16:34:21] [INFO] =========== End Post-Migration NTFS Task ===========
```

### Understanding Post-Migration Errors

The "Access is denied" messages shown above can be expected for symbolic links and junction points.

**Key indicators of successful completion:**

- "Successfully processed" shows thousands of files were updated
- "Failed processing" typically shows 18 files (the symbolic links)
- Task completion time is logged
- Scheduled task is deleted after completion
