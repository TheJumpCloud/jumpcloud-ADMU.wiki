The JumpCloud Agent can help admins migrate domain accounts to Local accounts by invoking the ADMU remotely.

As with any automation task, information about systems needs to be gathered prior to running any scripts. In order to automate the process of migrating AD users on multiple systems, the JumpCloud agent must first be installed on the systems you wish to migrate. The agent will remotely gather user data from the systems to migrate.

## Overview

The workflows described in this document can be used to remotely migrate AD users on devices where the JumpCloud agent is already installed. When the JumpCloud agent is installed on a device, the agent will query and store data about the device. This data is accessible through the JumpCloud Administrator Console and our [API](https://docs.jumpcloud.com/api/2.0/index.html#tag/System-Insights).

### Remote Migration

#### Migration with API Key vs System Context API

In order to associate/bind a JumpCloud user to a device during remote migration, an API call to JumpCloud must be made while the ADMU tool is performing migration on an AD user. This API call can be done either with an API Key or the [System Context API](https://jumpcloud.com/support/use-system-context-authorization-with-jumpcloud-apis).

Devices can be enrolled in a JumpCloud Organization in several different ways. Only devices enrolled using an JumpCloud Administrator's [ConnectKey](https://jumpcloud.com/support/understand-the-agent#understanding-the-connect-key) are eligible to use the [System Context API](https://jumpcloud.com/support/use-system-context-authorization-with-jumpcloud-apis). If devices in your organization were enrolled using the user portal or though automated device enrollment (using a non-admin ConnectKey), these devices would not be eligible to use the System Context API key.

If your AD devices are eligible to use the System Context API, the [Remote Migration](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU-Advanced-Deployment/InvokeFromJCAgent/3_ADMU_Invoke.ps1) script will not require you to enter an API Key/ OrgID.

If your AD devices are not eligible to use the System Context API, an API Key/ OrgID must be supplied when using the [Remote Invocation](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU-Advanced-Deployment/InvokeFromJCAgent/3_ADMU_Invoke.ps1) script.

### Prerequisites

- GitHub Account (Optional if storing CSV in GitHub)
- JumpCloud Admin Account API Key (Optional if using the System Context API)
- [JumpCloud PowerShell Module](https://jumpcloud.com/support/install-the-jumpcloud-powershell-module) installed on a local device
- AD users and devices to migrate

There are generally three phases to the migration process:

#### Phase 1: Install the JumpCloud Agent on AD Devices

In order to migrate devices remotely, the JumpCloud agent needs to be installed on AD managed devices. Refer to the JumpCloud documentation for [Installing the JumpCloud Agent](https://jumpcloud.com/support/install-the-agent-from-command-line#windows) to install the agent on managed devices.

Any device that needs to be migrated should have the JumpCloud Agent installed. In the next phase, data collected by the JumpCloud agent will be used to identify AD users to migrate.

#### Phase 2: Collect Data and Plan for Migration

After installing the JumpCloud agent on all (or at least most) of the AD devices to migrate, data from each of these devices will be used to identify the AD users on each device and which users you plan to migrate. There are two scripts that can be used to get this data as a CSV and optionally update this data if you plan to use the System Context API for binding.

1. [Collect Data](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU-Advanced-Deployment/InvokeFromJCAgent/1_ADMU_Collect.ps1): Searching for and recording data about the systems. This script can be run on any local device.
2. [Update Data](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU-Advanced-Deployment/InvokeFromJCAgent/2_ADMU_Update.ps1): Updating the CSV and optionally adding new data to the CSV.

These two scripts have recently been updated, to support new features added to the ADMU as of the [2.8.0 release of the tool](https://github.com/TheJumpCloud/jumpcloud-ADMU/releases/tag/v2.8.0).

##### Collecting Data

The [Collect Data](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU-Advanced-Deployment/InvokeFromJCAgent/1_ADMU_Collect.ps1) script is intended to be run on some JumpCloud Administrators local device. This script requires the [JumpCloud PowerShell Module](https://jumpcloud.com/support/install-the-jumpcloud-powershell-module) be installed.

To run the data collection script, save script on your local device, `CD` into the directory you saved the script and run it using one of the following methods. **Note** Using GitHub to store this data is optional.

###### Run the script and save the CSV in the present working directory:

This command will export the data as a CSV in the current directory (or another directory of your choosing).

```powershell
./1_ADMU_Collect.ps1 -ExportToCSV -ExportPath $PWD
```

###### Run the script and save the CSV in GitHub:

Within GitHub create a private repository called `JumpCloud-ADMU-Discovery`. This repository name can be changed as long as the `$GHRepoName` variable is updated to match the repository name.

This command will create a CSV of data and also export the data to a GitHub repository

```powershell
./1_ADMU_Collect.ps1 -ExportToGitHub -GitHubUsername "your-gh-username" -GitHubToken "your-gh-token" -GitHubRepoName "Jumpcloud-ADMU-Discovery"
```

![gh-repo](images/gh-repo.png)

After creating a CSV or optionally using a private GitHub repository to store this data. Open the CSV and view it's contents, the CSV file should look something like this:

| SID                                                | LocalPath               | LocalComputerName | LocalUsername                                      | JumpCloudUserName | JumpCloudUserID | JumpCloudSystemID        | SerialNumber |
| -------------------------------------------------- | ----------------------- | ----------------- | -------------------------------------------------- | ----------------- | --------------- | ------------------------ | ------------ |
| S-1-12-1-1616384916-1297768490-51239584-3993624739 | C:\Users\GeorgeCostanza | Win-George22T     | GeorgeCostanza                                     |                   |                 | 68025540f5256aad5ea2a962 | 0982455f     |
| S-1-12-1-1616384916-1297768490-51239584-3993624739 | C:\Users\GeorgeCostanza | GeorgeC-24F       | S-1-12-1-1616384916-1297768490-51239584-3993624739 |                   |                 | 67e1db3b0be5cffca16bc27e | beaf868e     |

The CSV should contain a header for:

- SID - The Security Identifier of the AD user profile
- LocalPath - The local path of the AD User profile
- LocalComputerName - The name of the device
- LocalUsername - The local username of the AD user profile (this may display as the SID if the device has not contacted the domain in a while)
- JumpCloudUserName - The JumpCloud username of which the AD user will be migrated to
- JumpCloudUserID - The JumpCloud user ID of the user (optional and only required if using the System Context API)
- JumpCloudSystemID - The JumpCloud system ID of the device
- SerialNumber - The serial number of the device

Each row should be populated with data from AD users on devices the JumpCloud agent is installed on. In order to migrate these users, the `JumpCloudUserName` field should be populated with the JumpCloud username of a matching JumpCloud use you want to migrate the AD user to. This field is required for the remote migration script to work.

If you are using the System Context API, the `JumpCloudUserID` field should be populated with the JumpCloud user ID of the user you want to bind to the device. If you've manually populated a `JumpCloudUserName` in a row of data the [Update Data](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU-Advanced-Deployment/InvokeFromJCAgent/1_ADMU_Update.ps1) script will perform a lookup of the JumpCloud username and populate the `JumpCloudUserID` field with the corresponding JumpCloud user ID.

##### Updating Data

The [Update Data](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU-Advanced-Deployment/InvokeFromJCAgent/1_ADMU_Update.ps1) script can be used to add additional rows to the CSV and to update the `JumpCloudUserID` field with the corresponding JumpCloud user ID if a `JumpCloudUserName` is populated in the CSV. This script is intended to be run on any local device with the JumpCloud PowerShell module installed.

To run the update script, save the script on your local device, `CD` into the directory you saved the script and run it using one of the following methods. **Note** Using GitHub to store this data is optional.

###### Run the script and save the CSV in the present working directory:

This command takes a `FilePath` parameter which should be the path of the CSV from the previous script. This command will import the CSV and update and `JumpCloudUserID` fields where the `JumpCloudUserName` field is populated.

It will also query the JumpCloud API for any new devices and AD users that have been added to the organization since the first script was run and add them to the CSV.

```powershell
./2_ADMU_Update.ps1 -FilePath ./jcdiscovery.csv
```

After running the update script (assuming the `JumpCloudUserName` column was populated for a row), the CSV should look something like this:

| SID                                                | LocalPath               | LocalComputerName | LocalUsername                                      | JumpCloudUserName | JumpCloudUserID          | JumpCloudSystemID        | SerialNumber |
| -------------------------------------------------- | ----------------------- | ----------------- | -------------------------------------------------- | ----------------- | ------------------------ | ------------------------ | ------------ |
| S-1-12-1-1616384916-1297768490-51239584-3993624739 | C:\Users\GeorgeCostanza | Win-George22T     | GeorgeCostanza                                     | george.costanza   | 67dc4dcff81ebe26fcec1311 | 68025540f5256aad5ea2a962 | 0982455f     |
| S-1-12-1-1616384916-1297768490-51239584-3993624739 | C:\Users\GeorgeCostanza | GeorgeC-24F       | S-1-12-1-1616384916-1297768490-51239584-3993624739 | george.costanza   | 67dc4dcff81ebe26fcec1311 | 67e1db3b0be5cffca16bc27e | beaf868e     |

The `JumpCloudUserID` field should be populated with the corresponding JumpCloud user ID of the user you want to bind to the device. If you are using the System Context API to associate users to devices, this field is required. If you are using an API Key to associate users to devices, this field is optional.

During this phase, the CSV file can be edited and saved locally or on GitHub. The remote migration script will reference this data when performing the migration on devices.

#### Phase 3: Remote Migration

In this phase, the [Remote Migration](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU-Advanced-Deployment/InvokeFromJCAgent/3_ADMU_Invoke.ps1) script will be used to remotely migrate AD users on devices. The remote migration script should be saved as a JumpCloud command. When the command is run on a device, it will download the CSV data either from GitHub or through directly as a CSV uploaded to the JumpCloud command.

The remote migration script will search the CSV for a matching `LocalComputerName`, `SerialNumber` and non-null `JumpCloudUserName` and attempt to migrate users with the JumpCloud ADMU executable file downloaded and saved to `C:\Windows\Temp\gui_jcadmu.exe` by the migration script.

##### Remote Migration Requirements

A remote migration will fail and exit if the following conditions are not met:

- The CSV row contains a null `JumpCloudUserName` field
- The device running the migration script does not match a `LocalComputerName` and `SerialNumber` in the CSV
- (Optional) The `JumpCloudUserID` field is null and the `$SystemContextBinding` parameter is set to `$true` in the script

##### Remote Migration Steps

Copy the contents of the [Remote Migration](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU-Advanced-Deployment/InvokeFromJCAgent/3_ADMU_Invoke.ps1) script and create a new JumpCloud command in the administrator console.

Populate each of the required variables for the script.

Refer to the ADMU documentation for [parameter behavior](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU/Docs/Start-Migration.md)

```pwsh
# CSV or Github input
$dataSource = 'csv' # csv or github

# CSV variables only required if the dataSource is set to 'csv' this is the name of the CSV uploaded to the JumpCloud command
$csvName = 'jcdiscovery.csv'

# Github variables only required if dataSource is set to 'github' and the csv is stored in a remote repo
$GitHubUsername = ''
$GitHubToken = '' # https://github.com/settings/tokens needs token to write/create repo
$GitHubRepoName = 'Jumpcloud-ADMU-Discovery'

# ADMU variables
$TempPassword = 'Temp123!Temp123!'
$LeaveDomain = $true
$ForceReboot = $true
$UpdateHomePath = $false
$AutoBindJCUser = $true
$BindAsAdmin = $false # Bind user as admin (default False)
$JumpCloudAPIKey = '' # This field is required if the device is not eligible to use the systemContext API/ the systemContextBinding variable is set to false
$JumpCloudOrgID = '' # This field is required if you use a MTP API Key
$SetDefaultWindowsUser = $true # Set the default last logged on windows user to the JumpCloud user (default True)
$ReportStatus = $false # Report status back to JumpCloud Description (default False)

# Option to shutdown or restart
# Restarting the system is the default behavior
# If you want to shutdown the system, set the postMigrationBehavior to Shutdown
# The 'shutdown' behavior performs a shutdown of the system in a much faster manner than 'restart' which can take 5 mins form the time the command is issued
$postMigrationBehavior = 'Restart' # Restart or Shutdown

# option to bind using the systemContext API
$systemContextBinding = $false # Bind using the systemContext API (default False)
# If you want to bind using the systemContext API, set the systemContextBinding to true
# The systemContextBinding option is only available for devices that have enrolled a device using a JumpCloud Administrators Connect Key
# for more information, see the JumpCloud documentation: https://docs.jumpcloud.com/api/2.0/index.html#section/System-Context
```

If using a CSV, set the `$dataSource` variable to `csv` and upload the CSV to the JumpCloud command.

![command-upload-csv-in-jumpcloud-console](images/command-file.png)

If using GitHub, set the `$dataSource` variable to `github` and populate the `$GitHubUsername`, `$GitHubToken` and `$GitHubRepoName` variables.

![command-window-in-jumpcloud-console](images/command-window.png)

The remote migration script should be run on the same systems the discovery script was run. User accounts will be remotely converted to local accounts and if the auto-bind parameter is set those users will be bound as JumpCloud users to those systems.

![command-scope-in-jumpcloud-console](images/command-scope.png)

It's recommended to change the default timeout command time of this script in the JumpCloud console as some accounts with larger data sets can take more than the default two min timeout to complete migration. There's no harm in increasing the value to 900 seconds (15 mins).

![command-timeout-in-jumpcloud-console](images/command-timeout.png)

When the JumpCloud command has run on some device, there should be a command result object for that invocation. A successful migration should have a command result with an exit code of `0`. The Verbose logs of the ADMU tool are streamed to the JumpCloud command result log. Additional logs are stored in each device's `C:\Windows\Temp\jcadmu.log` file.

![command-results-in-jumpcloud-console](images/command-results.png)

When `$ReportStatus = $true`, the script updates the Device description field for a close to real-time migration updates. This makes it easier to check on the status of the migration since command results does not output all the logs until the script if fully done running.
<img width="915" height="142" alt="image" src="https://github.com/user-attachments/assets/a31cbdd2-bff7-4a0d-a2e4-aefa732f156e" />

