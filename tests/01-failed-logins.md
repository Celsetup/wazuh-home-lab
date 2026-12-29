# Test 1: Failed Windows Logins

**Date:** 29 December 2026  
**Agent:** WindowsHost

## Goal
Check that Wazuh detects failed login attempts.

## Steps
1. Run `runas /user:fakeuser cmd` 10 times with a wrong password.
2. Check the Windows Security log for event ID 4625.
3. Search for the events in the Wazuh dashboard.

### 1. Run `runas /user:fakeuser cmd` 10 times with a wrong password.
Secondary Logon (seclogon) is a built-in Windows service that lets you launch specific programs or tasks under a different user account, or with elevated permissions, without logging out of your current session.  
`runas` is the command that asks the service to do it.
Here, using it allows us to quickly test whether Wazuh correctly detects a failed login, by trying to run a program as a user that doesn't exist. Each attempt fails and Windows records it as Event ID 4625, without the risk of locking out a real account.
```powershell
PS C:\WINDOWS\system32> runas /user:fakeuser cmd
Enter the password for fakeuser:
Attempting to start cmd as user "WINDOWS-AGENT\fakeuser" ...
RUNAS ERROR: Unable to run - cmd
1326: The user name or password is incorrect. 
```

### 2. Check the Windows Security log for event ID 4625
Windows Event ID 4625 means "An account failed to log on". It records a failed authentication attempt in the Windows Security log.
Ran the following command:
```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} -MaxEvents 10
```
Results:
```
TimeCreated                      Id LevelDisplayName Message                                                            
-----------                      -- ---------------- -------                                                            
29/12/2026 4:47:26 pm          4625 Information      An account failed to log on....                                    
29/12/2026 4:47:21 pm          4625 Information      An account failed to log on....                                    
29/12/2026 4:47:14 pm          4625 Information      An account failed to log on....                                    
29/12/2026 4:47:10 pm          4625 Information      An account failed to log on....                                    
29/12/2026 4:44:14 pm          4625 Information      An account failed to log on....                                    
29/12/2026 4:41:55 pm          4625 Information      An account failed to log on....                                    
29/12/2026 4:41:53 pm          4625 Information      An account failed to log on....                                    
29/12/2026 4:41:50 pm          4625 Information      An account failed to log on....                                    
29/12/2026 4:41:42 pm          4625 Information      An account failed to log on....                                    
29/12/2026 4:41:29 pm          4625 Information      An account failed to log on.... 
```
Similarly, in Event Viewer, after filtering for Event ID 4625, the logs can be seen.  
![Failed Logins in Event Viewer](../screenshots/test1-failed-logins.png)

### 3. Search for the events in the Wazuh dashboard.
Navigating to the Threat Hunting view on Wazuh, I added a filter `event.code is 4625` to show the failed authentication logs.
![filter](../screenshots/test1-filter-added.png)

Wazuh showed 10 matching events.
![Wazuh Events](../screenshots/test1-wazuh.events.png)

Expanding one event to note down several key details:
| Field | Value |
|---|---|
| Event code | 4625 (failed logon) |
| Time | 29 Dec 2026, 16:47:26 SGT |
| Agent | WindowsHost |
| Account making the attempt | wazuh |
| Target account | fakeuser |
| SubStatus | 0xc0000064 (user name does not exist) |
| Logon type | 2 (interactive) |
| Logon process | seclogo (Secondary Logon) |
| Source IP | ::1 (local machine) |
| Rule | Logon failed - fakeuser |
| Rule ID | 3d0ef19c-dec0-5aea-a5e0-3bd6b30f1d4b |
| Rule level | Low |
| MITRE ATT&CK | T1110 (Brute Force), T1078 (Valid Accounts) |

## Analysis
Wazuh detected a failed logon for `fakeuser`, an account that does not exist. The expanded event shows it came from the local machine through Secondary Logon, which matches the `runas` test. The Windows Security log showed 10 failed logons (event ID 4625) between 16:41 and 16:47. Repeated failures like this could indicate password guessing if unexplained, but here they were expected test activity. The rule level was Low and tagged with MITRE T1110 (Brute Force).

## Response if this were real
I would check:
- How many attempts were there in the specific window of time
- Where the attempts came from (e.g. which IP address)
- Which accounts were targeted
- Whether a successful login (4624) followed, which would indicate that an account has likely been compromised
