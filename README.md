# Home SOC Lab

This is a small security operations (SOC) lab I built at home on an old desktop. It runs a Wazuh SIEM server and a Windows 10 endpoint as virtual machines in Hyper-V. I can reach the server from anywhere over Tailscale. I ran two simple attacks against the Windows VM and checked that Wazuh detected them.

## Goals

- Turn a spare PC into an always-on lab server I can reach remotely without opening ports on my router.
- Learn how a SIEM collects endpoint logs and turns them into alerts.
- Simulate common attacker behavior and practice triaging the alerts like a SOC analyst.

## Hardware

- Dell OptiPlex 7010, Intel Core i7-3770, 16 GB RAM (4 x 4 GB)
- Windows 10 Pro (enrolled in Extended Security Updates)
- About 160 GB of free disk at the start

16 GB is tight, so the VMs are sized to fit: about 5 GB for the host, 6 GB for the Wazuh server and 3 GB for the Windows endpoint.

## Tools

- **Hyper-V** for virtualization
- **Ubuntu Server 24.04 LTS** for the Wazuh server VM
- **Wazuh 5.0.0** all-in-one (manager, indexer, dashboard)
- **Windows 10 Pro** VM as the monitored endpoint, with the Wazuh agent
- **Tailscale** and **Remote Desktop** for remote access to the host
- **PowerShell** (including PowerShell Direct) and **SSH** for administration

## Architecture

```mermaid
flowchart LR
    laptop["My laptop"] -- "Tailscale + RDP" --> host

    subgraph host["OptiPlex 7010 - Windows 10 Pro + Hyper-V"]
        switch["Hyper-V Default Switch (NAT)"]
        wazuh["wazuh-srv<br/>Ubuntu Server 24.04<br/>Wazuh 5.0.0 all-in-one<br/>4 vCPU / 6 GB / 50 GB"]
        win["win-target<br/>Windows 10 Pro<br/>Wazuh agent<br/>2 vCPU / 3 GB / 40 GB"]
        wazuh --- switch
        win --- switch
        win -- "agent events" --> wazuh
    end

    host -- "browser to dashboard" --> wazuh
```

## Build steps (summary)

1. Patched the host, enrolled it in Windows 10 ESU, and set sleep to Never.
2. Installed Tailscale with "Run unattended" and turned on Remote Desktop with Network Level Authentication. Now I connect from my laptop over Tailscale.
3. Enabled Hyper-V.
4. Created the `wazuh-srv` VM and installed Ubuntu Server 24.04 with OpenSSH.
5. Installed Wazuh 5.0.0 with the official installation assistant and logged into the dashboard.
6. Created the `win-target` VM from official Microsoft media with a local account.
7. Enrolled `win-target` as a Wazuh agent using an enrollment token.
8. Ran the attack simulations and triaged the alerts.

Full details: [docs/setup.md](docs/setup.md). Problems I hit along the way: [docs/troubleshooting.md](docs/troubleshooting.md).

## Attacks simulated

| Test | What I did | MITRE ATT&CK |
|---|---|---|
| Brute force | Typed the wrong password for `labuser` many times at the Windows login screen | T1110 Brute Force |
| Backdoor admin | Created a new local user `backdoor` and added it to the Administrators group | T1136 Create Account, T1098 Account Manipulation |

## Detections

Wazuh picked up both tests from the Windows event logs:

- 9 x "Logon failed - labuser"
- "New user account created" and "User account backdoor modified", plus medium-level findings for the user being added to a group and the account changes
- The MITRE ATT&CK panel showed Brute Force, Valid Accounts, Account Manipulation and Create Account, among others

With no filters applied, the dashboard showed 29 events from win-target over 24 hours: 9 medium, 13 low and 7 informational.

![Threat Hunting overview, all findings](screenshots/17-threat-hunting-all-findings.png)

Full write-up, including how I triaged them: [docs/detections.md](docs/detections.md).

## Triage

For each alert I checked which agent and account it came from and when it happened, and compared it with what I had done. One failed logon, "Logon failed - PSDirectVMLegacy", wasn't part of either attack. It came from me connecting to the VM with PowerShell Direct. Separating my own admin activity from the "attacker's" was a good reminder of how noisy real logs are.

## What I'd improve next

- Add Sysmon to the Windows VM for process and network visibility.
- Write a custom Wazuh detection rule.
- Run attacks over the network from a separate attacker VM instead of only on the endpoint itself.
- Try Wazuh Active Response to automatically block an attacker.
- Move the VMs off the Default Switch to a network with fixed addresses.
- Upgrade the RAM so more VMs can run at once.
