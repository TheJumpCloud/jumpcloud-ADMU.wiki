## Prerequisites

An administrator planning to use the ADMU tool must have the following prerequisites:

* Windows 8.1 or 10 System
    * Bound to an AD Domain
    * Domain-bound user account on system
    * System with [Domain Secure Channel](https://github.com/TheJumpCloud/jumpcloud-ADMU/wiki/computer-account-secure-channel) in 'good condition'
* JumpCloud
    * JumpCloud Tenant
    * JumpCloud user to assign to system

### Software Prerequisites
* [Microsoft Windows 10 ADK](https://docs.microsoft.com/en-us/windows-hardware/get-started/adk-install)
* [Microsoft Visual C++ Runtime](https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads)
<<<<<<< HEAD
* JumpcCloud Windows Agent
=======
* JumpCloud Windows Agent
>>>>>>> e051642ea164edebec53b743326055df18e388f3

### Legal Prerequisites
The ADMU leverages Windows and Microsoft tools to create copies of domain accounts as local system accounts. Users of the GUI ADMU will be prompted to accept the [end user license agreement](https://github.com/TheJumpCloud/jumpcloud-ADMU/wiki/eula-legal-explanation) when using the tool.

## Overview

Assuming a domain-bound Windows 10 system is scheduled to be managed by JumpCloud. An administrator can employ the ADMU tool to migrate a domain user on that system to a local account, simultaneously leaving the domain and installing JumpCloud. The ADMU was designed to provide admins with a robust tool to migrate domain users to JumpCloud managed users.

## Single vs. Multi-System ADMU

The ADMU is distributed as both a GUI and PowerShell scripts. Administrators can employ the ADMU for individual systems or script mass deployments and migrate systems and system users en masse. In-depth documentation for the [ADMU GUI](https://github.com/TheJumpCloud/jumpcloud-ADMU/wiki/admu-gui) is provided for individual migration scenarios. The [advanced deployment scenarios](https://github.com/TheJumpCloud/jumpcloud-ADMU/wiki/advanced-deployment-scenarios) documentation is provided as a guiding light for mass deployment plans.

Currently, the tool only allows conversion of single user accounts per system, each run. Given the case that multiple domain users on a single system require migration, it is possible to run the tool multiple times to convert any number of accounts.
