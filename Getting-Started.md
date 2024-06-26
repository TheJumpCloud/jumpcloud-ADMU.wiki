## Prerequisites

An administrator planning to use the ADMU tool must have the following prerequisites:

- Windows 8.1, 10, 11 Systems
  - Bound to an AD Domain or Entra ID (Azure AD) with a Domain or Entra ID (Azure AD) profile on the system.
- JumpCloud
  - JumpCloud Tenant
  - JumpCloud user to assign to system

## Overview

Assuming a domain-bound Windows 10 system is scheduled to be managed by JumpCloud. An administrator can employ the ADMU tool to migrate a domain user on that system to a local account, simultaneously leaving the domain and installing JumpCloud. The ADMU was designed to provide admins with a robust tool to migrate domain users to JumpCloud managed users.

### What are the limitations

For known issues and limitations, please see the [Limitations of Account Conversion](./Limitations-of-User-Account-Conversion.md) documentation.

## Single vs. Multi-System ADMU

The ADMU is distributed as both a GUI and PowerShell scripts. Administrators can employ the ADMU for individual systems or script mass deployments and migrate systems and system users en masse. In-depth documentation for the [ADMU GUI](https://github.com/TheJumpCloud/jumpcloud-ADMU/wiki/admu-gui) is provided for individual migration scenarios. The [advanced deployment scenarios](https://github.com/TheJumpCloud/jumpcloud-ADMU/wiki/advanced-deployment-scenarios) documentation is provided as a guiding light for mass deployment plans.

Currently, the tool only allows conversion of single user accounts per system, each run. Given the case that multiple domain users on a single system require migration, it is possible to run the tool multiple times to convert any number of accounts.

Beginning with version 2.7.0 there exists a button to rerun the application post-migration.
![alt text](images/migrationStatus.png)
