The ADMU has been developed with large scale deployments in mind. Organizations with multiple domain-bound systems should be able to mass migrate systems using ADMU. 

The scripts and process are in development and subject to change. Examples are provided to show potential use cases with the tool and inspire custom workflows.

The current scripts can be found in the following subfolder [jumpcloud-ADMU-Advanced-Deployment](https://github.com/TheJumpCloud/jumpcloud-ADMU/tree/master/jumpcloud-ADMU-Advanced-Deployment)

The process can be broken down into three steps:
  * [PS Remoting](Powershell-Remoting) - Enable PS Remoting on target Windows systems
  * [Invoke-admu-discovery](Invoke-admu-discovery) - Query target Windows system accounts
  * [Invoke-admu-migration](Invoke-admu-migration) - Call conversion script using discovery script output
