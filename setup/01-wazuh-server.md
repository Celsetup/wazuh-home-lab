# Wazuh Server Setup

## Environment
| _ | _ |
|---|---|
| Hypervisor | VMware Workstation Pro [version] |
| OS | Ubuntu Desktop 26.04.1 LTS |
| CPU / RAM / Disk | 4 vCPU / 8 GB / 50 GB |
| Network | NAT |
| Wazuh | 5.0.0 (all-in-one) |

## 1. Install Wazuh
Installed Wazuh by download and running the installation assistant using the command found in the Wazuh documentation:
```bash
curl -sO https://packages.wazuh.com/production/5.x/installation-assistant/wazuh-install-5.0.0.sh && sudo bash ./wazuh-install-5.0.0.sh -a -id
```
Output:
```
INFO: --- Summary ---
INFO: You can access the web interface https://192.168.146.131/:443
INFO:     User: admin (Wazuh dashboard login and Wazuh indexer administrator)
INFO:     Password: <ADMIN_PASSWORD>
```

## 2. Access the dashboard
Opened `https://192.168.146.131/` and logged in as `admin` with the credentials given in the previous step.

## 3. Verify
Ran 
```bash
sudo systemctl status wazuh-manager wazuh-indexer wazuh-dashboard --no-pager
```
and observed that  `wazuh-manager`, `wazuh-indexer` and `wazuh-dashboard` were all active (running).  

Logged in to the Wazuh dashboard successfully.

![Dashboard](../screenshots/dashboard-home.png)
