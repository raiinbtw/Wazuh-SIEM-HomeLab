# Wazuh-SIEM-HomeLab
## 🎯 Overview 
The main objective of this lab is to simulate what it is to be a SOC Analyst and gain hands-on experience with industry tools to familiarize myself for the workforce.

- Deployed Wazuh 5.0.0 on Ubuntu 24.04 LTS over VirtualBox bridged networking so the dashboard is reachable from the Windows 11 host.

<img width="1915" height="948" alt="wazuh-homescreen" src="https://github.com/user-attachments/assets/a5ca663f-8ce8-4e57-b56e-56e4911e8979" />

## VirtualBox Specs
- `Ubuntu 24.04 LTS`
- `8GB RAM`
- `50GB Disk`
- `4 CPU Cores`
- `Network: Bridged Adapter`
<img width="1091" height="853" alt="vm-specs" src="https://github.com/user-attachments/assets/06ddacf4-9b1c-43ff-9415-09a60fb8b703" />

## Simulated Events & Alert Triage

### Test 1: Failed Logon / Brute-Force Simulation (Windows 11)
- **Endpoint:** `MegaMind` (Windows 11 host agent)
- **Simulation:** Ran `1..4 | ForEach-Object { net use \\localhost\C$ "WrongPassword123" /user:fakeuser 2>$null }` in PowerShell to trigger Windows authentication failures.
- **Alerts Triggered:**
  - `Logon failed - fakeuser` (Low severity)
  - `Explicit credentials used on this host - fakeuser` (Informational severity)
- **MITRE ATT&CK Mapping:** `Brute Force` (T1110) and `Valid Accounts` (T1078)
- **Triage Notes:** Checked the logs and confirmed these failed logins came from my own lab test targeting a fake account (fakeuser). In a real SOC, my next steps would be to look up where the attempts came from (IP/computer name), check if any login succeeded right after (Event ID 4624), and see if the same thing is happening on other machines in the network.

<img width="1911" height="915" alt="01threat-detected" src="https://github.com/user-attachments/assets/5105f845-70ec-49a8-bdcb-9c08ed61b924" />

<details>
<summary><b>Line Breakdown</b></summary>

- **Simulation of brute-force**: `1..4 | ForEach-Object { net use \\localhost\C$ "WrongPassword123" /user:fakeuser 2>$null }`
  - `1..4` = 1,2,3,4 (list of numbers 1-4)
  - `| ForEach-Object { ... }` = Pipes the list to run everything in the curly braces 4 times given by the 1-4 list.
  - `net use \\localhost\C$` = Attempting to connect to the local Windows host's hidden administrative share `C$`. To add clarification on `C$` it exists by default in a Windows system and because it's a hidden folder we need to authenticate that we can access it, which is why it's perfect to simulate an attack on it.
  - `"WrongPassword123" /user:fakeuser` = Login credentials that don't exist to simulate an attack of fake credentials.
  - `2>$null` = Much like in C++ we get a `stderr` when something is wrong, using this command we can suppress it and keeps the console clean so Windows can still record the security event log. 2 is equivalent to an error message while 1 would be a standard output, `2 >` means that we are funneling(redirecting) the error message into a void/null meaning it will do/show nothing.

</details>

## Troubleshooting log
- **Partial Install & missing dependency -** Used '-o' flag to overwrite incomplete download of Wazuh.
- **Access from VM to Host -** Had to switch from 'NAT' to 'Bridged Adapter' to access Wazuh on host (Windows 11 system) could open Wazuh UI.
- **Password Locating -** Used '/etc/wazuh-indexer/export/credentials.env' to obtain password credential to access Wazuh on host machine.
