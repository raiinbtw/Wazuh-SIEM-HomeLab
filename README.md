# Wazuh-SIEM-HomeLab
- Deployed Wazuh 5.0.0 on Ubuntu 24.04 LTS over VirtualBox Bridged networking so the dashboard is reachable from the Windows 11 host.

<img width="1915" height="948" alt="wazuh-homescreen" src="https://github.com/user-attachments/assets/a5ca663f-8ce8-4e57-b56e-56e4911e8979" />

## Troubleshooting log
* **Partial Install & missing dependency -** Used '-o' flag to overwrite incomplete download of Wazuh.
* **Access from VM to Host -** Had to switch from 'NAT' to 'Bridged Adapter' to access Wazuh on host (Windows 11 system) could open Wazuh UI.
* **Password Locating -** Used '/etc/wazuh-indexer/export/credentials.env' to obtain password credential to access Wazuh on host machine.
# VirtualBox Specs
- Ubuntu 24.04 LTS
- 8GB RAM
- 50GB Disk
- 4 CPU Cores
- Network: Bridged Adapter
<img width="1091" height="853" alt="vm-specs" src="https://github.com/user-attachments/assets/06ddacf4-9b1c-43ff-9415-09a60fb8b703" />

