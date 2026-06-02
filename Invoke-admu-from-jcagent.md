The JumpCloud Agent can help admins migrate domain accounts to local accounts by invoking the ADMU remotely.

As with any automation task, information about systems needs to be gathered prior to running any scripts. In order to automate the process of migrating AD users on multiple systems, the JumpCloud agent must first be installed on the systems you wish to migrate.

## Overview

The workflows described in this document can be used to remotely migrate AD users on devices where the JumpCloud agent is already installed. When the JumpCloud agent is installed on a device, the agent will query and store data about the device. This data is accessible through the JumpCloud Administrator Console and our [API](https://docs.jumpcloud.com/api/2.0/index.html#tag/System-Insights).

## Migration Approaches

As of ADMU version 2.12.0, there are **two approaches** for remote migration:

1. **CSV-Based Migration**
2. **Description-Based Migration**

Both approaches use the same [Remote Migration Script](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU-Advanced-Deployment/InvokeFromJCAgent/3_ADMU_Invoke.ps1), but differ in how migration data is gathered and stored. Choose the approach that best fits your organization's workflow.

The following sections outline the prerequisites and steps for each approach. At the highest level, both approaches involve:

- Installing the JumpCloud agent on AD managed devices
- Collecting migration data (either via CSV or device description)
- Editing the migration data (determining which AD users to migrate to a valid JumpCloud user)
- Deploying the migration script as a JumpCloud Command to perform the migrations remotely

## Prerequisites

- JumpCloud Admin Account
- JumpCloud Admin API Key (required for CSV approach or if not using System Context API)
- [JumpCloud PowerShell Module](https://jumpcloud.com/support/install-the-jumpcloud-powershell-module) installed on a local device (for CSV approach)
- AD users and devices to migrate

---

## Approach 1: CSV-Based Migration

In this approach, a CSV file is generated using the [JumpCloud PowerShell Module](https://jumpcloud.com/support/install-the-jumpcloud-powershell-module) to collect data about AD users on devices with the JumpCloud agent installed. The CSV file is then edited manually to specify which AD users to migrate, and finally uploaded to a JumpCloud Command to perform the migrations.

### Phase 1: Install the JumpCloud Agent on AD Devices

In order to migrate devices remotely, the JumpCloud agent needs to be installed on AD managed devices. Refer to the JumpCloud documentation for [Installing the JumpCloud Agent](https://jumpcloud.com/support/install-the-agent-from-command-line#windows) to install the agent on managed devices.

Any device that needs to be migrated should have the JumpCloud Agent installed. In the next phase, data collected by the JumpCloud agent will be used to identify AD users to migrate.

### Phase 2: Collect and Update Migration Data

After installing the JumpCloud agent on AD devices, use two scripts to collect data about AD users and prepare a CSV file for migration.

#### Step 1: Collect Data

The [Collect Data](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU-Advanced-Deployment/InvokeFromJCAgent/1_ADMU_Collect.ps1) script queries the JumpCloud API for device and user data. Run this script on your local device with the JumpCloud PowerShell Module installed.

Before

```powershell
./1_ADMU_Collect.ps1 -ExportToCSV -ExportPath $PWD
```

This generates a CSV file in the current directory with the following structure:

| SID                                                | LocalPath               | LocalComputerName | LocalUsername  | JumpCloudUserName | JumpCloudUserID | JumpCloudSystemID        | SerialNumber |
| -------------------------------------------------- | ----------------------- | ----------------- | -------------- | ----------------- | --------------- | ------------------------ | ------------ |
| S-1-12-1-1616384916-1297768490-51239584-3993624739 | C:\Users\GeorgeCostanza | Win-George22T     | GeorgeCostanza |                   |                 | 68025540f5256aad5ea2a962 | 0982455f     |
| S-1-12-1-1616384916-1297768490-51239584-3993624739 | C:\Users\GeorgeCostanza | GeorgeC-24F       | GeorgeCostanza |                   |                 | 67e1db3b0be5cffca16bc27e | beaf868e     |

Each row represents an AD user discovered on a device. The CSV should contain:

- **SID** - The Security Identifier of the AD user profile
- **LocalPath** - The local path of the AD user profile
- **LocalComputerName** - The name of the device
- **LocalUsername** - The local username of the AD user profile
- **JumpCloudUserName** - **(Required)** The JumpCloud username to migrate this AD user to
- **JumpCloudUserID** - The JumpCloud user ID (required for System Context API binding)
- **JumpCloudSystemID** - The JumpCloud system ID of the device
- **SerialNumber** - The serial number of the device

**Manually populate the `JumpCloudUserName` column** for each AD user you want to migrate. This field is required for the migration script to process the user.

#### Step 2: Update Data

The [Update Data](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU-Advanced-Deployment/InvokeFromJCAgent/2_ADMU_Update.ps1) script performs two functions:

1. Looks up JumpCloud user IDs for usernames you populated
   1. If a username does not exist in JumpCloud, this script will leave the `JumpCloudUserID` field blank
   2. If a username exists, it will populate the `JumpCloudUserID` field accordingly
2. Adds any new devices/users discovered since the initial collection
   1. New rows will be appended to the existing CSV file

```powershell
./2_ADMU_Update.ps1 -FilePath ./jcdiscovery.csv
```

After running this script, the CSV will be populated with JumpCloud user IDs:

| SID                                                | LocalPath               | LocalComputerName | LocalUsername  | JumpCloudUserName | JumpCloudUserID          | JumpCloudSystemID        | SerialNumber |
| -------------------------------------------------- | ----------------------- | ----------------- | -------------- | ----------------- | ------------------------ | ------------------------ | ------------ |
| S-1-12-1-1616384916-1297768490-51239584-3993624739 | C:\Users\GeorgeCostanza | Win-George22T     | GeorgeCostanza | george.costanza   | 67dc4dcff81ebe26fcec1311 | 68025540f5256aad5ea2a962 | 0982455f     |
| S-1-12-1-1616384916-1297768490-51239584-3993624739 | C:\Users\GeorgeCostanza | GeorgeC-24F       | GeorgeCostanza | george.costanza   | 67dc4dcff81ebe26fcec1311 | 67e1db3b0be5cffca16bc27e | beaf868e     |

The `JumpCloudUserID` field is required if you're using the System Context API for user binding. If using an API Key for binding, this field is optional.

### Phase 3: Remote Migration with CSV

Copy the contents of the [Remote Migration Script](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU-Advanced-Deployment/InvokeFromJCAgent/3_ADMU_Invoke.ps1) and create a new JumpCloud Command in the administrator console.

Set the data source to CSV:

```pwsh
# CSV or Description input
$dataSource = 'CSV' # CSV or Description
```

Upload your CSV file to the JumpCloud Command:

![command-upload-csv-in-jumpcloud-console](images/command-file.png)

Configure the migration parameters in the script. Refer to the ADMU documentation for [parameter behavior](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU/Docs/Start-Migration.md).

---

## Approach 2: Description-Based Migration

This approach (available in ADMU v2.12.0+) uses a recurring script to query each device and store migration data directly in the device's description field. No CSV file is needed.

### Phase 1: Install the JumpCloud Agent on AD Devices

In order to migrate devices remotely, the JumpCloud agent needs to be installed on AD managed devices. Refer to the JumpCloud documentation for [Installing the JumpCloud Agent](https://jumpcloud.com/support/install-the-agent-from-command-line#windows) to install the agent on managed devices.

### Phase 2: Deploy the Device Query Script

Deploy the [DeviceQuery.ps1](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU-Advanced-Deployment/InvokeFromJCAgent/DeviceInit/DeviceQuery.ps1) script as a **recurring JumpCloud Command** scoped to Windows devices.

This script:

- Discovers AD users on each device (via `jcosqueryi.exe` and the `ProfileList` registry hive)
- Detects which users have already been migrated by checking for the `.ADMU` suffix on `ProfileImagePath`
- Captures profile activity signals for each user — last interactive login (`Win32_UserProfile.LastUseTime`), last `NTUSER.DAT` write time, an agreement flag between the two, and the on-disk profile size in GB — so admins can pick the right user on a multi-user device
- Uses the System Context API to write a JSON inventory of users to the device's `description` field
- Sets a top-level `admu` system attribute summarizing the device's overall state, so you can filter the System List in the Console for devices that need attention

#### Configuring the default user state

Some devices have many AD profiles, but most are stale — only one or two are real candidates for migration. The `$DefaultUserState` script parameter (top of `DeviceQuery.ps1`) controls how newly-discovered users are written to the description:

```pwsh
# DeviceQuery.ps1
$DefaultUserState = 'Auto'   # Auto | Pending | Skip
```

| Value     | Behavior                                                                                                                                                       |
| --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Auto`    | **(Default)** `Pending` if exactly **one** fresh AD user is found on the device, `Skip` if **more than one** is found. Single-user devices migrate automatically; multi-user devices wait for an admin to identify the correct user. |
| `Pending` | Every fresh user is marked `Pending` and queued for migration. Use this when you know every discovered user is a real migration candidate.                    |
| `Skip`    | Every fresh user is marked `Skip`. An admin must explicitly flip the desired user to `Pending` before any migration will run on that device.                  |

Already-migrated users (those with a `.ADMU`-suffixed profile path) are always marked `Complete` regardless of `$DefaultUserState`.

#### Example device description JSON

A device with a **single fresh AD user** (under default `Auto` mode) gets that user marked `Pending`:

```json
[
  {
    "st": "Pending",
    "msg": "Planned",
    "sid": "S-1-12-1-1616384916-1297768490-51239584-3993624739",
    "localPath": "C:\\Users\\GeorgeCostanza",
    "un": null,
    "uid": null,
    "lastLogin": "2025-12-05T17:42:22.7950000Z",
    "lastWrite": "2025-12-05T17:43:01.4120000Z",
    "lastLoginValid": true,
    "profileSize": 12.47
  }
]
```

A device with **multiple fresh AD users** (under default `Auto` mode) gets every user marked `Skip` until an admin picks one. The discovery fields make it easy to spot the active user — here, George logged in yesterday and has 12 GB on disk, while Reid's profile hasn't been written to in over a year and is essentially empty:

```json
[
  {
    "st": "Skip",
    "msg": "Multiple AD users found; awaiting admin selection",
    "sid": "S-1-12-1-1616384916-1297768490-51239584-3993624739",
    "localPath": "C:\\Users\\GeorgeCostanza",
    "un": null,
    "uid": null,
    "lastLogin": "2025-12-05T17:42:22.7950000Z",
    "lastWrite": "2025-12-05T17:43:01.4120000Z",
    "lastLoginValid": true,
    "profileSize": 12.47
  },
  {
    "st": "Skip",
    "msg": "Multiple AD users found; awaiting admin selection",
    "sid": "S-1-12-1-3466645622-1152519358-2404555438-459629385",
    "localPath": "C:\\Users\\ReidSullivan",
    "un": null,
    "uid": null,
    "lastLogin": "2025-12-04T21:29:05.0660000Z",
    "lastWrite": "2024-09-18T03:11:42.1000000Z",
    "lastLoginValid": false,
    "profileSize": 0.08
  }
]
```

A user that has already been migrated by ADMU on a previous run appears as:

```json
{
  "st": "Complete",
  "msg": "User previously migrated",
  "sid": "S-1-12-1-1616384916-1297768490-51239584-3993624739",
  "localPath": "C:\\Users\\GeorgeCostanza.ADMU",
  "un": null,
  "uid": null,
  "lastLogin": "2025-12-05T17:42:22.7950000Z",
  "lastWrite": "2025-12-05T17:43:01.4120000Z",
  "lastLoginValid": true,
  "profileSize": 12.47
}
```

**JSON field definitions:**

| Field            | Description                                                                                                                                                                                                                                                                          |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `st`             | User-level migration state. One of `Pending`, `Skip`, `Complete`, or `Error`. The migration script in Phase 4 only acts on entries with `st = Pending`.                                                                                                                            |
| `msg`            | Human-readable message tied to the state (e.g. `Planned`, `Multiple AD users found; awaiting admin selection`, `User previously migrated`).                                                                                                                                         |
| `sid`            | Windows Security Identifier of the AD user. Used as the join key when DeviceQuery merges a fresh discovery with the existing description.                                                                                                                                            |
| `localPath`      | Local path to the user profile.                                                                                                                                                                                                                                                      |
| `un`             | **(Required for migration)** JumpCloud username to migrate this user to. Populate manually in Phase 3.                                                                                                                                                                              |
| `uid`            | JumpCloud user ID. Required when using the System Context API for binding (`$systemContextBinding = $true` in the migration script).                                                                                                                                                |
| `lastLogin`      | Timestamp (UTC, ISO-8601) of the user's last interactive login, sourced from `Win32_UserProfile.LastUseTime`. Useful but occasionally unreliable — Windows doesn't always update this on every session.                                                                              |
| `lastWrite`      | Timestamp (UTC, ISO-8601) of the last write to the profile's `NTUSER.DAT` registry hive. This is generally a **more reliable** signal of recent user activity than `lastLogin`.                                                                                                       |
| `lastLoginValid` | `true` when `lastLogin` and `lastWrite` agree within 24 hours, `false` when they disagree, or `null` when either timestamp is missing. A `false` value is a flag that `lastLogin` may be stale and you should trust `lastWrite` instead when picking the active user.                |
| `profileSize`    | On-disk size of the user profile in **gigabytes** (e.g. `0.08`, `12.47`), rounded to two decimals. A near-zero value typically indicates a stub or stale profile. Computed on first discovery and cached on subsequent DeviceQuery runs (see *Idempotency* below).                   |

#### Device-level `admu` attribute

In addition to the description, DeviceQuery sets a top-level system attribute named `admu` that rolls up the per-user states into a single device-level value. Use this in the Console (System List → filter on attribute) to quickly find devices that need work.

| `admu` value | Meaning                                                                                                                                       |
| ------------ | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `Pending`    | At least one user is `Pending`, **or** every user is `Skip` and none are `Complete` (multi-user device awaiting admin selection).            |
| `InProgress` | At least one user has a custom in-flight state (typically set by the migration script when `$ReportStatus = $true`).                         |
| `Error`      | At least one user has `st = Error`.                                                                                                           |
| `Complete`   | Every user is either `Complete` or `Skip`, and at least one is `Complete`. Nothing more to do on this device.                                |

#### Idempotency: re-running DeviceQuery

DeviceQuery is designed to run on a recurring schedule and is safe to re-run. When merging a fresh discovery into an existing description, it joins on `sid` and treats fields in two distinct buckets:

- **Discovery-observed fields** — `localPath`, `lastLogin`, `lastWrite`, `lastLoginValid`, `profileSize` — are **always refreshed** on every run, so admins always see the most recent activity signals when deciding which user to migrate. Legacy entries written before these fields existed are backfilled in place.
- **Admin-curated fields** — `st`, `msg`, `un`, `uid` — are **preserved** across runs. The only auto-overwrite of these fields is when discovery confirms a user has been migrated since the last run (a `.ADMU` profile suffix is detected): the entry transitions to `st = 'Complete'` with `msg = 'User previously migrated'`.

Additional rules:

- **New users** (SID not present in the existing description) are appended with the resolved default state.
- **Skip users persist.** Skipped entries are kept in the description so admins can later flip them to `Pending`. They are *not* deleted on re-discovery.
- **Admin-set state is protected from `$DefaultUserState`.** An admin who changed a user from `Skip` to `Pending` (or vice versa) in the Console will not have their choice silently reverted, even if the script's resolved default state would disagree.

**Performance note for `profileSize`:** computing the on-disk size of a user profile is a recursive directory walk that can be expensive for large profiles. DeviceQuery reads the existing description before re-scanning and **reuses the cached `profileSize`** for any SID whose `localPath` is unchanged. The size is recomputed only when the SID is new, the `localPath` has changed, or the existing entry has no cached value (e.g. legacy data, or an entry written by `Build-MigrationDescription` during a live migration). If you want to force a fresh measurement, change the `localPath` of the entry or clear the `profileSize` field before the next run.

### Phase 3: Populate JumpCloud User Mappings and Queue Users

After DeviceQuery has populated each device's description, an admin curates the JSON to identify which user on each device should be migrated.

For each device, do the following:

1. **Identify the user to migrate.** On multi-user devices (everything `Skip` under `Auto` mode), use the discovery fields to pick the correct account:
   - `lastWrite` is the most reliable activity signal — it reflects when the user's `NTUSER.DAT` was last modified.
   - `lastLogin` is convenient but can be stale; if `lastLoginValid` is `false`, trust `lastWrite` over `lastLogin`.
   - `profileSize` (in GB) helps distinguish a real, lived-in profile from a stub or an account that never logged in. A near-zero value strongly suggests the profile is not the right migration target.
   - `localPath` confirms which Windows username corresponds to each entry.
2. **Flip the chosen user's `st` from `Skip` to `Pending`.** No action needed if the user is already `Pending` (single-user `Auto` device).
3. **Populate `un`** with the JumpCloud username for that user.
4. **Populate `uid`** with the JumpCloud user ID (only required when using the System Context API for binding).
5. **Leave the other entries as `Skip`.** They will be ignored by the migration script in Phase 4 and remain in the description as a record of the discovered profiles.

For example, on a multi-user device the admin sees this — George logged in yesterday with 12 GB of profile data; Reid's profile hasn't been written to in over a year and is essentially empty:

```json
[
  { "st": "Skip", "msg": "Multiple AD users found; awaiting admin selection", "sid": "S-1-12-1-...-3993624739", "localPath": "C:\\Users\\GeorgeCostanza", "un": null, "uid": null, "lastLogin": "2025-12-05T17:42:22Z", "lastWrite": "2025-12-05T17:43:01Z", "lastLoginValid": true,  "profileSize": 12.47 },
  { "st": "Skip", "msg": "Multiple AD users found; awaiting admin selection", "sid": "S-1-12-1-...-459629385",  "localPath": "C:\\Users\\ReidSullivan",   "un": null, "uid": null, "lastLogin": "2024-03-11T08:14:09Z", "lastWrite": "2024-03-11T08:14:55Z", "lastLoginValid": true,  "profileSize": 0.08 }
]
```

The admin flips George (the active user) to `Pending` and leaves Reid's stale profile as `Skip`. DeviceQuery will continue to refresh `lastLogin`/`lastWrite`/`lastLoginValid`/`profileSize` on every run, but it will not touch the admin-curated `st`/`msg`/`un`/`uid`:

```json
[
  { "st": "Pending", "msg": "Planned",                                             "sid": "S-1-12-1-...-3993624739", "localPath": "C:\\Users\\GeorgeCostanza", "un": "george.costanza", "uid": "67dc4dcff81ebe26fcec1311", "lastLogin": "2025-12-05T17:42:22Z", "lastWrite": "2025-12-05T17:43:01Z", "lastLoginValid": true,  "profileSize": 12.47 },
  { "st": "Skip",    "msg": "Multiple AD users found; awaiting admin selection",   "sid": "S-1-12-1-...-459629385",  "localPath": "C:\\Users\\ReidSullivan",   "un": null,               "uid": null,                       "lastLogin": "2024-03-11T08:14:09Z", "lastWrite": "2024-03-11T08:14:55Z", "lastLoginValid": true,  "profileSize": 0.08 }
]
```

This curation can be done by:

1. **Manually editing** the device description in the JumpCloud Console.
2. **Using a script** to parse the description JSON, look up JumpCloud usernames/IDs, and PUT the updated JSON back via the [Systems API](https://docs.jumpcloud.com/api/2.0/index.html#tag/Systems). Subsequent DeviceQuery runs will leave your `Pending` selection alone (see *Idempotency* above).

### Phase 4: Remote Migration with Description

Copy the contents of the [Remote Migration Script](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU-Advanced-Deployment/InvokeFromJCAgent/3_ADMU_Invoke.ps1) and create a new JumpCloud Command.

Set the data source to Description:

```pwsh
# CSV or Description input
$dataSource = 'Description' # CSV or Description
```

When the script runs on a device, it will:

1. Read the device's own description field via the System Context API.
2. Parse the JSON and select only entries where **all** of the following are true:
   - `st` is `Pending` (entries marked `Skip`, `Complete`, or `Error` are ignored).
   - `un` is populated.
   - `uid` is populated *if* `$systemContextBinding = $true`.
3. Migrate those users using the ADMU executable.

No CSV upload is required for this approach. Skip users left in the description by Phase 3 are ignored by the migration script and remain in the device's description as a record of the discovered profiles.

---

## Remote Migration Configuration

Both migration approaches use the same [Remote Migration Script](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU-Advanced-Deployment/InvokeFromJCAgent/3_ADMU_Invoke.ps1). Configure these variables based on your migration requirements:

### Migration with API Key vs System Context API

To associate/bind a JumpCloud user to a device during migration, an API call to JumpCloud must be made. This can be done with:

1. **API Key** - Use an admin API key (`$systemContextBinding = $false`)
2. **System Context API** - Device makes API calls on its own behalf (`$systemContextBinding = $true`)

Devices enrolled using an admin's [ConnectKey](https://jumpcloud.com/support/understand-the-agent#understanding-the-connect-key) are eligible to use the [System Context API](https://jumpcloud.com/support/use-system-context-authorization-with-jumpcloud-apis). Devices enrolled via user portal or non-admin ConnectKey require an API Key.

### Script Configuration Variables

```pwsh
# Data source: CSV or Description
$dataSource = 'CSV' # CSV or Description

# CSV variables (only required if dataSource is 'CSV')
$csvName = 'jcdiscovery.csv' # Name of the CSV file uploaded to the command

# ADMU migration parameters
$TempPassword = 'Temp123!Temp123!'
$LeaveDomain = $true
$ForceReboot = $true
$UpdateHomePath = $false
$AutoBindJCUser = $true
$BindAsAdmin = $false # Bind user as admin (default False)
$JumpCloudAPIKey = '' # Required if systemContextBinding is false
$JumpCloudOrgID = '' # Required if using MSP API Key
$SetDefaultWindowsUser = $true # Set last logged on user (default True)
$ReportStatus = $false # Update device description with status (default False)

# Post-migration behavior
$postMigrationBehavior = 'Restart' # Restart or Shutdown

# Option to remove the existing MDM
$removeMDM = $false # Remove the existing MDM (default false)

# System Context API binding
$systemContextBinding = $false # Bind using System Context API (default False)
```

Refer to the ADMU documentation for [parameter behavior](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU/Docs/Start-Migration.md).

## Running the Remote Migration

### Remote Migration Requirements

A remote migration will fail and exit if:

- The `JumpCloudUserName` (CSV) or `un` (Description) field is null/empty
- The device does not match expected identifiers in the data source
- The `JumpCloudUserID`/`uid` field is null when using System Context API (`$systemContextBinding = $true`)

### Command Scope and Timeout

Scope the command to the devices you want to migrate:

![command-scope-in-jumpcloud-console](images/command-scope.png)

**Increase the command timeout** to at least 900 seconds (15 minutes) for accounts with large profiles:

![command-timeout-in-jumpcloud-console](images/command-timeout.png)

### Monitoring Migration Results

When the command completes, check the command result:

- **Exit code 0** indicates successful migration
- Verbose ADMU logs are streamed to the command result
- Additional logs stored at `C:\Windows\Temp\jcadmu.log` on each device

![command-results-in-jumpcloud-console](images/command-results.png)

When `$ReportStatus = $true`, the script updates the device description field with near real-time migration updates, making it easier to monitor progress:

<img width="915" height="142" alt="image" src="https://github.com/user-attachments/assets/a31cbdd2-bff7-4a0d-a2e4-aefa732f156e" />
