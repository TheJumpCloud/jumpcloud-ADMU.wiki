The JumpCloud Agent can help admins migrate domain accounts tolLocal accounts by invoking the ADMU remotely. As with any automation task, information about systems needs to be gathered prior to running any scripts. In order to automate the process of migrating users across multiple systems, the JumpCloud agent must first be installed on the systems you wish to migrate. The agent will remotely gather user data from the systems to migrate.

## Prerequisites

- GitHub Account
- JumpCloud Admin Account API Key
- JumpCloud PowerShell Module installed on a local device

There are two steps to the remote migration process.

1. [Collect Data & Upload CSV](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU-Advanced-Deployment/InvokeFromJCAgent/1_ADMU_Collect.ps1): Searching for and recording data about the systems. This script can be run on any local device.
2. [Remote Invocation](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU-Advanced-Deployment/InvokeFromJCAgent/3_ADMU_Invoke.ps1): Remotely trigger the ADMU on systems to migrate their intended users. This script is to be uploaded to a JumpCloud Command and run on systems through JumpCloud

The first script takes data collected by the JumpCloud agent for every device in your organization. That data is combined into a single CSV file and uploaded to GitHub. This script can be run locally on a system. The generated CSV file must be manually edited to inform the second script which users should be migrated to corresponding JumpCloud usernames.

The second script is to be run as a JumpCloud Command. It references the CSV created in the first script and attempts to migrate users and systems based on the data in the generated CSV file.

**[Collect Data & Upload CSV](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU-Advanced-Deployment/InvokeFromJCAgent/1_ADMU_Collect.ps1)**

---

In order to gather data about systems, a location to store data is required. In these scripts data will be written back to a private GitHub Repository. In order to write data to a private github repository, a personal access token with [full repo access](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token) is required.

Within GitHub create a private repository called `JumpCloud-ADMU-Discovery`. This repository name can be changed as long as the `$GHRepoName` variable is updated to match the repository name.

![gh-repo](images/gh-repo.png)

On a local device, download the [collection script](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU-Advanced-Deployment/InvokeFromJCAgent/1_ADMU_Discovery.ps1) and open it using a text editor.

Populate the variables:

`$GHUsername` - This is your GitHub account username.
`$GHToken` - This is the generated GitHub token with required rights.
`$GHRepoName` - This is the name that will be used when creating the GitHub repo.

After editing these variables save the file.

In a PowerShell terminal window with the JumpCloud Agent already installed. Run the `Connect-JCOnline` command to connect to your JumpCloud Organization. When prompted, enter you administrator API Key.

Run the script through the PowerShell terminal window:

```powershell
PS ./path/to/1_ADMU_Collect.ps1
Upload of CSV complete
Wrote 85 lines to the GitHub CSV file
```

The CSV file should be written to the repo if it does not already exist

![gh-repo-update](images/gh-repo-update.png)

The script should fetch all JumpCloud systems in the organization, filter users that are managed by AD and upload that list of user to the GitHub repository under the file "jcdiscovery.csv".

Each user should contain an entry for:

```powershell
SID
LocalPath
LocalComputerName
LocalUsername
JumpCloudUserName
SerialNumber
```

The LocalUserName field will display a username unless the system secure channel is broken, in which case the account SID will be displayed.

If the script is run multiple times on the same system it will overwrite the csv file with the latest user data.

This "jcdiscovery.csv" file can be edited directly on GitHub or with a local CSV editor. The invoke script will reference this file on GitHub when migrations are attempted on individual machines. Each row contains an AD user, the `JumpCloudUserName` cell needs to be populated for any user that should be migrated on any device.

**[Remote Invocation](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU-Advanced-Deployment/InvokeFromJCAgent/3_ADMU_Invoke.ps1)**

---

The [invoke script](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU-Advanced-Deployment/InvokeFromJCAgent/3_ADMU_Invoke.ps1) will download the jcdiscovery.csv to the system, install the ADMU PowerShell module, search the CSV for a matching "LocalComputerName", "SerialNumber" and non-null "JumpCloudUserName" and invoke the ADMU with the values in the corresponding row.

Example CSV:
|SID |LocalPath |LocalComputerName|LocalUsername |JumpCloudUserName|SerialNumber|
|---------------------------------------------|------------------|-----------------|---------------------------------------------|-----------------|-----|
|S-1-5-21-41106789-669517676-457226549-1065 |C:\Users\someadmin|JOE-61AC71RME1D |JOE-61AC71RME1D\bob.fay | |qHFa02aB2ZQjNTSvOQ2345asdf
|S-1-5-21-156575111-3938707022-2951340204-1159|C:\Users\bobfay |JOEWORKMAN181C |S-1-5-21-156575111-3938707022-2951340204-1159|bob.fay |OroWZSP62OtrAGiJnp1234fdad|

If for example, the "JOEWORKMAN181C" system ran the invoke script, it would download the entire CSV, compare it's hostname and serial number to values in the CSV and in this case attempt to migrate the user SID "S-1-5-21-156575111-3938707022-2951340204-1159" to a local user "bob.fay"

Copy the contents of the [invoke script](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU-Advanced-Deployment/InvokeFromJCAgent/3_ADMU_Invoke.ps1) and create a new JumpCloud command in the administrator console.

Populate each of the required variables

Refer to the ADMU documentation for [parameter behavior](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU/Docs/Start-Migration.md)

```pwsh
# Github vars
$GHUsername = '' # YOUR GH Username
$GHToken = '' # YOUR GH TOken # https://github.com/settings/tokens needs token to write/create repo
$GHRepoName = 'Jumpcloud-ADMU-Discovery'

# ADMU vars
$TempPassword = 'Temp123!Temp123!' # This temp password can be changes but will be overwritten when a JumpCloud user is associated to the new local account
$LeaveDomain = $true # Option to leave the domain
$ForceReboot = $true # Option to reboot (or shutdown) device post migration
$UpdateHomePath = $false # Option to update the homepath directory, typically there's no need to do this
$AutobindJCUser = $true # Option to associate (bind) the JumpCloud user to the newly migrated local account
$BindAsAdmin = $false # Bind user as admin (default False)
$JumpCloudAPIKey = '' # YOUR Admin api key
$JumpCloudOrgID = '' # YOUR ORG ID; This field is required if you use a MTP API Key
$SetDefaultWindowsUser = $true # Set the default last logged on windows user to the JumpCloud user (default True)

# Option to shutdown or restart
# Restarting the system is the default behavior
# If you want to shutdown the system, set the postMigrationBehavior to Shutdown
# The 'shutdown' behavior performs a shutdown of the system in a much faster manner than 'restart' which can take 5 mins form the time the command is issued
$postMigrationBehavior = 'Shutdown' # Restart or Shutdown
```

![command window in jumpcloud console](/images/command-window.png)

The remote invoke script should be run on the same systems the discovery script was run. User accounts will be remotely converted to local accounts and if the auto-bind parameter is set those users will be bound as JumpCloud users to those systems.

![command scope in jumpcloud console](/images/command-scope.png)

It's recommended to change the default timeout command time of this script in the JumpCloud console as some accounts with larger data sets can take more than the default two min timeout to complete migration. There's no harm in increasing the value to 900 seconds (15 mins).

![command timeout in jumpcloud console](/images/command-timeout.png)

When the JumpCloud command has run on some device, there should be a command result object for that invocation. A successful migration should have a command result with an exit code of `0`. The Verbose logs of the ADMU tool are streamed to the JumpCloud command result log. Additional logs are stored in each device's `C:\Windows\Temp\jcadmu.log` file.

![command results in jumpcloud console](/images/command-results.png)
