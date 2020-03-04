```powershell
#$Computers = ('10ent17091', '10ent18031', '10ent18091', '10pro17091', '10pro18031', '7pro1')
$ScriptBlock = {
   unblock-file c:\jcadmu\powershell\Functions.ps1; cd c:\jcadmu\powershell\ ; import-module .\Functions.ps1; Start-Migration -DomainUserName 'john.wick' -JumpCloudUserName 'jwick4' -TempPassword 'Temp123!' -JumpCloudConnectKey 'CONNECTKEY' -AcceptEULA $true -InstallJCAgent $false -LeaveDomain $false -ForceReboot $true -AZureADProfile $false
}
$ConnectionTest = $Computers | ForEach-Object {
    Test-NetConnection -ComputerName:($_) -WarningAction:('SilentlyContinue')
}
$OnlineComputers = $ConnectionTest | Where-Object { $_.PingSucceeded }
$OfflineComputers = $ConnectionTest | Where-Object { -not $_.PingSucceeded }
If (-not [System.String]::IsNullOrEmpty($OfflineComputers))
{
    $OfflineComputers | ForEach-Object { Write-Warning ('Computer is offline: ' + $_.ComputerName.ToUpper()) }
}
If (-not [System.String]::IsNullOrEmpty($OnlineComputers))
{
    $SessionOptions = New-PSSessionOption -IdleTimeout:(60000)
    $Command = Invoke-Command -ComputerName:($OnlineComputers.ComputerName) -ScriptBlock:($ScriptBlock) -InDisconnectedSession -SessionOption:($SessionOptions)
    $Results = $Command | Receive-PSSession
    $Command | Remove-PSSession
    $Results
}

```