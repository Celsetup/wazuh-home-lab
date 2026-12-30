# Test 2: New Local Administrator Account

**Date:** 30 December 2026  
**Agent:** WindowsHost

## Goal
Check that Wazuh detects a new local account being created and added to the Administrators group.

## Possible Scenario
An attacker has compromised a standard employee account and then gained administrator rights. To keep access even if the employee's password is reset, they create a new local administrator account.

This test starts **after** privilege escalation: the commands were run from an administrator PowerShell.

## Steps
1. Create a new user `testuser` and add the user to the `Administrators` group.
2. Check the Windows Security log for event IDs 4720 and 4732.
3. Search for the events in the Wazuh dashboard.

### 1. Create a new user 'testuser' and add the user to the `Administrators` group.
Users in the `Administrators` group have complete and unrestricted access to the computer/domain. This means they can change system configurations, install software, access sensitive data like passwords, and more.

In PowerShell (Admin):
```powershell
net user testuser * /add
net localgroup Administrators testuser /add
```
`net user` is a command used to view, create, enable/disable or delete user accounts.  
`net localgroup` is a command used to manage group memberships.
Making changes with these commands, such as creating accounts or modifying groups, requires administrator rights.

### 2. Check the Windows Security log for event IDs 4720 and 4732.
| Event ID | Event Description |
|---|---|
| 4720 | A user account was created |
| 4732 | A member was added to a security-enabled local group |

The events were indeed captured in the Windows Security Logs.  
In Event Viewer:  
![Windows logs](../screenshots/test2-event-viewer-logs.png)

Looking closer, the first log with Event ID 4720 shows the `testuser` account being created:  
![Account created](../screenshots/test2-event-viewer-account-creation.png)

On this machine, newly created accounts are automatically added to the `Users` group, as seen in the second log:  
![Users group](../screenshots/test2-event-viewer-users-group.png)

The third log then shows the account being added to the `Administrators` group:  
![Administrators group](../screenshots/test2-event-viewer-administrators-group.png)

### 3. Search for the events in the Wazuh dashboard.
Navigating to Wazuh's Threat Hunting view, a filter was applied for event IDs 4720 and 4732:
![Wazuh filter](../screenshots/test2-filter-added.png)

Both event types were detected in Wazuh, as seen below:
![Wazuh alerts](../screenshots/test2-wazuh-logs.png)

Expanding each event in Wazuh:
 
| Field | Account created | Added to Users | Added to Administrators |
|---|---|---|---|
| Event code | 4720 | 4732 | 4732 |
| Time (30 Dec 2026, SGT) | 22:27:18 | 22:27:18 | 22:27:35 |
| Agent | WindowsHost | WindowsHost | WindowsHost |
| Account making the change | wazuh | wazuh | wazuh |
| Target account | testuser | testuser (matched by SID) | testuser (matched by SID) |
| Target group | N/A | Users | Administrators |
| Logon ID | 0x50295 | 0x50295 | 0x50295 |
| Outcome | Success | Success | Success |
| Rule | New user account created | User added to group Users | User added to privileged group Administrators |
| Rule ID | 2353d6c7-48d8-5386-9965-31dc2c0c9929 | 064f4f28-0cc7-559a-85f9-27226ec6c856 | 58cbf651-55c9-5a41-8b2c-132be9cf4902 |
| Rule level | Low | Medium | Medium |
| MITRE ATT&CK | T1136 (Create Account), T1136.001, T1136.003 | T1098 (Account Manipulation) | T1098 (Account Manipulation) |

## Analysis
According to the Wazuh logs, user `testuser` was created and added to the `Administrators` group 17 seconds later. 
All three events share Logon ID 0x50295, showing they came from the same logon session.  

The addition to **Users** happens automatically when `net user /add` creates an account. The addition to **Administrators** is the key event, as it gives the new account full control of the machine. An attacker who has already gained administrator privileges could use it to maintain access (AKA persistence), even if the originally compromised account is secured.

The rules map to MITRE ATT&CK T1136 (Create Account), a persistence technique, and T1098 (Account Manipulation), used for persistence or privilege escalation. For this test, T1136.001 (Local Account) applies. The account creation rule is also tagged T1136.003 (Cloud Account), which does not apply to a local account.

Suggestion: The routine addition to Users is rated Medium, the same level as the addition to Administrators. Lowering it could reduce noise.

## Response if this were real
1. Check for an approved change request and verify with IT.
2. Review logons and processes before and after the changes.
3. Escalate if the activity is unexplained.
4. With approval, disable the account and isolate the machine. Refrain from deleting the account altogether to preserve any evidence.
5. Find out how administrator rights were obtained originally (e.g. via social engineering), and document the incident.

## Cleanup
To reset the lab, the `testuser` account has been deleted.
```powershell
net user testuser /delete
```
`testuser` account has been confirmed to be deleted (Event ID 4726):
![cleanup](../screenshots/test2-cleanup.png)
