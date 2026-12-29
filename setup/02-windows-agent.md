# Windows Agent Setup

## Environment
| - | - |
|---|---|
| OS | Windows 11 Home |
| CPU / RAM / Disk | 2 vCPU / 4 GB / 64 GB |
| Network | NAT |
| Computer / Agent name | `windows-agent` / `WindowsHost` |
| Agent version | 5.0.0 |

## 1. Test the connection
```powershell
Test-NetConnection 192.168.146.131 -Port 1514
Test-NetConnection 192.168.146.131 -Port 1515
```
Result: `TcpTestSucceeded : True` for both ports.

## 2. Deploy the agent
In the dashboard, chose **Deploy new agent**, selected Windows and entered the server IP `192.168.146.131` and agent name `WindowsHost`.

## 3. Start the agent
Ran the command generated in the last step in PowerShell (Admin).
```powershell
Invoke-WebRequest -Uri https://packages.wazuh.com/production/5.x/windows/wazuh-agent-5.0.0.msi 
-OutFile $env:tmp\wazuh-agent-5.0.0.msi; msiexec.exe /i $env:tmp\wazuh-agent-5.0.0.msi
/q WAZUH_ENROLLMENT_TOKEN='REDACTED' WAZUH_AGENT_NAME='WindowsHost' | Out-Null;
if ($LASTEXITCODE -ne 0) { Write-Error "The installation failed with exit code $LASTEXITCODE." }
```

## 4. Verify
```powershell
Get-Service *wazuh*
```
Output:
```powershell
Status   Name               DisplayName
------   ----               -----------
Running  WazuhSvc           Wazuh
```
