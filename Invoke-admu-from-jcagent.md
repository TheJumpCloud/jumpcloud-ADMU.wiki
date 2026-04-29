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

- Discovers AD users on each device
- Uses the System Context API to write migration data to the device's description field
- Stores data as JSON in the device record

#### Example Device Description JSON

After the DeviceQuery script runs, each device's description field will contain JSON like this:

```json
[
  {
    "st": "Pending",
    "msg": "Planned",
    "sid": "S-1-12-1-1616384916-1297768490-51239584-3993624739",
    "localPath": "C:\\Users\\GeorgeCostanza",
    "un": null,
    "uid": null,
    "lastLogin": "2025-12-05T17:42:22.7950000Z"
  },
  {
    "st": "Pending",
    "msg": "Planned",
    "sid": "S-1-12-1-3466645622-1152519358-2404555438-459629385",
    "localPath": "C:\\Users\\ReidSullivan",
    "un": null,
    "uid": null,
    "lastLogin": "2025-12-04T21:29:05.0660000Z"
  }
]
```

**JSON Field Definitions:**

- **st** - Migration status (Pending, Complete, Failed)
- **msg** - Status message (Planned, In Progress, etc.)
- **sid** - Security Identifier of the AD user
- **localPath** - Local path to the user profile
- **un** - **(Required)** JumpCloud username to migrate to
- **uid** - JumpCloud user ID (required for System Context API binding)
- **lastLogin** - Timestamp of the user's last login

### Phase 3: Populate JumpCloud User Mappings

After the DeviceQuery script has run and populated device descriptions, you need to manually populate the `un` (username) and `uid` (user ID) fields for each user you want to migrate.

This can be done by:

1. **Manually editing** the device description field in the JumpCloud console
2. **Using a script** to automate the mapping (sample automation script coming soon)

For each user object in the JSON, populate:

- `un` field with the JumpCloud username
- `uid` field with the JumpCloud user ID (if using System Context API)

### Phase 4: Remote Migration with Description

Copy the contents of the [Remote Migration Script](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU-Advanced-Deployment/InvokeFromJCAgent/3_ADMU_Invoke.ps1) and create a new JumpCloud Command.

Set the data source to Description:

```pwsh
# CSV or Description input
$dataSource = 'Description' # CSV or Description
```

When the script runs on a device, it will:

1. Read the device's own description field
2. Parse the JSON for users with populated `un` and `uid` fields
3. Migrate those users using the ADMU executable

No CSV upload is required for this approach.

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
