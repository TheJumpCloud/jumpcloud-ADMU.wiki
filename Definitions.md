## Windows ADK - Windows Assessment and Deployment Kit

Windows Assessment and Deployment Kit (ADK) for Windows provides new and improved deployment tools for automating large-scale deployments of Windows.

## USMT - User State Migration Tool

[Microsoft User State Migration Tool](https://docs.microsoft.com/en-us/windows/deployment/usmt/usmt-overview) (USMT) is a bundled utility in the Windows ADK.

## ADMU - Active Directory Migration Utility

The JumpCloud tool that utilizes USMT to convert domain bound systems and accounts to JumpCloud.

## Windows Profile
#FIXME - this should be more verbose, what am I looking at here??:

* A registry hive. The registry hive is the file NTuser.dat. The hive is loaded by the system at user logon, and it is mapped to the HKEY_CURRENT_USER registry key. The user's registry hive maintains the user's registry-based preferences and configuration.

* A set of profile folders stored in the file system. User-profile files are stored in the Profiles directory, on a folder per-user basis. The user-profile folder is a container for applications and other system components to populate with sub-folders, and per-user data such as documents and configuration files. Windows Explorer uses the user-profile folders extensively for such items as the user's Desktop, Start menu and Documents folder.

* App data folder contains data and settings related to applications. Each windows user/profile has its own broken down into roaming and local. If a system is domain joined, certain settings can roam across the domain vs local will only be specific to that user on that system.
