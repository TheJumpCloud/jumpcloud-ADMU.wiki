The ADMU has been developed with large scale deployments in mind. Organizations with multiple domain-bound systems should be able to mass migrate systems using ADMU.

The scripts and process are in development and subject to change. Examples are provided to show potential use cases with the tool and inspire custom workflows.

The current scripts can be found in the following subfolder [jumpcloud-ADMU-Advanced-Deployment](https://github.com/TheJumpCloud/jumpcloud-ADMU/tree/master/jumpcloud-ADMU-Advanced-Deployment)


The process can be broken down into three steps:
  * [Invoke-admu-discovery](Invoke-admu-discovery) - Query target Windows system accounts
  * [Invoke-admu-migration](Invoke-admu-migration) - Call conversion script using discovery script output

**New in v2.0.0**

[Invoking ADMU Via JumpCloud Agent And Commands](Invoke-admu-from-jcagent)

It is now possible to run the JC agent on domain bound systems. This means commands can be run against these domain bound systems to convert and bind the domain profiles to be managed by JumpCloud.

The following steps/scripts have been developed to be run against the domain bound systems via JumpCloud commands.

The scripts can be found in the following subfolder
[InvokeFromJCAgent](https://github.com/TheJumpCloud/jumpcloud-ADMU/tree/master/jumpcloud-ADMU-Advanced-Deployment/InvokeFromJCAgent)

There are 3 steps/scripts:
- 1_ADMU_Discovery.ps1
- 2_ADMU_Collate.ps1
- 3_ADMU_Invoke.ps1

