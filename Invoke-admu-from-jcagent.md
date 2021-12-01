The JumpCloud Agent can help admins migrate Domain accounts to Local Accounts by invoking the ADMU remotely. As with any automation task, information about systems needs to be gathered prior to running any scripts. In order to automate the process of migrating users across multiple systems, the JumpCloud agent must first be installed on the systems you wish to migrate. The agent will remotely gather user data from the systems to migrate.

There are three steps to the remote migration process.
1. [Discovery](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU-Advanced-Deployment/InvokeFromJCAgent/1_ADMU_Discovery.ps1): Searching for and recording data about the systems
2. [Investigation](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU-Advanced-Deployment/InvokeFromJCAgent/2_ADMU_Collate.ps1): Collecting the data, and deciding what users to migrate
3. [Remote Invocation](https://github.com/TheJumpCloud/jumpcloud-ADMU/blob/master/jumpcloud-ADMU-Advanced-Deployment/InvokeFromJCAgent/3_ADMU_Invoke.ps1): Remotely trigger the ADMU on systems to migrate their intended users. 

Each step requires the corresponding script to be run. Further instructions for each step may are detailed below:

**1_ADMU_Discovery.ps1**

---

Build JC system group to run discovery script/cmd against
Using a GitHub account create a personal access token scoped to 'full control of private repositories'

https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token

Fill in # Github vars at the top of the 1_ADMU_Discovery.ps1 script

`$GHUsername` - This is your github account username.

`$GHToken` - This is your generated github token with required rights.

`$GHRepoName` - This is the name that will be used when creating the github repo.

If you want to modify where the script output is saved you can change

`$newjsonoutputdir`

`$workingdir`

Run the cmd via the JC command runner on a group of systems that you want to collect profile information from.

Once run on each system a new repo will be created on the GH account 'Jumpcloud-ADMU-Discovery'
For each system it is run on a json file named COMPUTERNAME.json will be added to the repo.
This json, will contain the following values.

```pwsh
SID
LocalPath
LocalComputerName
LocalUsername
```

if can be translated otherwise it will output the SID if secure channel is in a broken state (e.g. offline >30 days)

`JumpCloudUserName`

If the script is run mutliple times on the same system it will overwrite with the latest domain profile data.

You could expand this script to 'auto remove' the system by utilizing 'system context api'.


**2_ADMU_Collate.ps1**

---
Once you have run the discovery script/command against the required systems and have the resulting COMPUTERNAME.json files in the GitHub repo. The next step is to collate and bring all the json files into a single csv for clean up and to ensure there will only be 1 domain profile per system, as this is all the ADMU can support currently.

The collate script also uses

```pwsh
$GHUsername
$GHToken
$GHRepoName
```

The collate script will download all the COMPUTERNAME.json files, convert and add all the json files to a single csv.
This csv will be outputted in the $discoverycsvlocation

Once you have this csv file, you can edit it as required keeping in mind the following.
- ADMU can only convert 1 domain profile per system
- The JumpCloudUserName must be filled in to know what the new user profile will be named and later bound to jc
- The JumpCloudUserName must already exist in JC to autobind

Once the csv has been cleaned and filled in it can be uploaded back to the GitHub repo as jcdiscovery.csv This will then be used in the final Invoke step. This should be done manually by dragging the csv onto the root of the repo in GH.

**3_ADMU_Invoke.ps1**

---
The final invoke script/cmd will download the jcdiscovery.csv to the system, install the ADMU powershell cmdlet and use the related computername row to invoke the admu.

Fill in the require vars at the top of the script to dictate the ADMU behaviors when it is invoked.

```pwsh
$JumpCloudUserName
$SelectedUserName
$TempPassword
$LeaveDomain
$ForceReboot
$UpdateHomePath
$InstallJCAgent
$AutobindJCUser
$JumpCloudConnectKey
$JumpCloudAPIKey
```