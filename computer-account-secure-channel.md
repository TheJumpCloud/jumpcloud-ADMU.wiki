## Computer Account Secure Channel
When a computer is bound to AD it forms a secure channel between the system and the domain controller. Once this has been established it renews automatically within compliance of various default and changeable settings. By default this secure channel is renegotiated every 30 days. Before that time it is renewed so Active Directory tasks,jobs and querys can occur. If it is not renewed the secure channel results in a broken state. In relation to the JumpCloud ADMU, querys about the domain accounts on a system can no longer resolve and the USMT will not work as expected.

Because of this, we have added a check infront of both the GUI and CLI tools. This will check the status of the 'Secure Channel' and error out or continue depending on the result.

How do I fix or repair the Secure Channel?
If the systems secure channel is in a broken state, the system must be able to connect to a domain controller. Then a powershell command can be run to repair the secure channel.

```powershell
Test-ComputerSecureChannel -Repair -Credential (Get-Credential)
```

Once this is run on the system and domain admin credentials provided, the command should return True if successful.

If the following powershell command is then run
```powershell
Test-ComputerSecureChannel -Verbose
```
It should now return "The secure channel between the local computer and the domain is in good condition."

The JumpCloud ADMU tool can now be rerun and should continue without error.

Further detailed information from Microsoft can be found [HERE](https://social.technet.microsoft.com/wiki/contents/articles/24644.detailed-concepts-secure-channel-explained.aspx
).