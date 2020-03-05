```powershell
$Computers = ('10ent17091', '10ent18031', '10ent18091', '10pro17091', '10pro18031', '7pro1')
$ScriptBlock = {
    $teststring = $env:computername + ' ' + $true
    return $teststring
    #import-module '\\JCADB2DC1\ADMU\Functions.ps1'; AgentIsOnFileSystem
    #unblock-file c:\jcadmu\powershell\Functions.ps1; cd c:\jcadmu\powershell\ ; import-module .\Functions.ps1; Start-Migration -DomainUserName 'john.wick' -JumpCloudUserName 'jwick4' -TempPassword 'Temp123!' -JumpCloudConnectKey 'JC-CONNECTKEY' -AcceptEULA $true -InstallJCAgent $true -LeaveDomain $true -ForceReboot $true -AZureADProfile $false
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
        Get-PSSession | ForEach-Object {Receive-PSSession -id  $_.ID} | out-file -FilePath C:\Windows\Temp\online_computer_results.txt
        $OfflineComputers | out-file -FilePath C:\Windows\Temp\offline_computer_results.txt
        $Command | Remove-PSSession  
}```