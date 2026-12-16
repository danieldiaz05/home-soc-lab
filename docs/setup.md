# Setup

This is how I built the lab, in the order I did it. Placeholders like `<SERVER-IP>` stand in for my real values.

## 1. Preparing the host

The host is a Dell OptiPlex 7010 (i7-3770, 16 GB RAM) running Windows 10 Pro. I kept my gaming PC out of this on purpose, so the lab lives on a machine with nothing personal on it.

- **Windows updates and ESU:** Windows 10 is out of mainstream support, so I installed all updates and enrolled in Extended Security Updates (Settings → Update & Security → Windows Update → Enroll now, using the free Windows Backup option). I did this before exposing any remote access.
- **Power:** set Sleep to Never so the server stays reachable. The screen can still turn off.

## 2. Remote access: Tailscale + RDP

I wanted to reach the server from anywhere without port forwarding on my router.

1. Installed Tailscale on the host from tailscale.com/download and signed in.
2. Turned on **Run unattended** (right-click the tray icon → Preferences), so Tailscale stays connected even when nobody is logged in.
3. Turned on Remote Desktop (Settings → System → Remote Desktop) and kept **Require Network Level Authentication** ticked.
4. Installed Tailscale on my laptop with the same account, then connected with Remote Desktop Connection to the host's Tailscale address (`<TAILSCALE-IP>`).

RDP isn't exposed to the internet. It's only reachable inside my Tailscale network.

## 3. Hyper-V

I enabled Hyper-V through **Turn Windows features on or off** → Hyper-V (both sub-items), then restarted. I manage everything from Hyper-V Manager.

![Hyper-V Manager](../screenshots/01-hyperv-manager.png)

Both VMs use the built-in **Default Switch**, which gives them internet access through the host using NAT, with no extra setup.

## 4. Wazuh server VM (`wazuh-srv`)

**VM settings** (New → Virtual Machine):

| Setting | Value |
|---|---|
| Generation | 2 |
| Memory | 6144 MB, Dynamic Memory off |
| Network | Default Switch |
| Disk | 50 GB |
| Processors | 4 |
| Secure Boot template | Microsoft UEFI Certificate Authority |

Wazuh's quickstart recommends 8 GB of RAM and more disk for an all-in-one server. I used 6 GB and 50 GB because the whole host only has 16 GB. That's been enough for one agent.

**Ubuntu Server 24.04 install choices:**
- Ubuntu Server (not minimized)
- Network: DHCP on eth0

![Ubuntu network screen](../screenshots/03-ubuntu-network.png)

- Storage: use the entire disk, with **LVM turned off** so the root partition gets the whole disk

![Ubuntu storage layout](../screenshots/04-ubuntu-storage.png)

- Server name `wazuh-srv`, and **Install OpenSSH server** ticked
- Ubuntu Pro and the featured snaps skipped

After the reboot I logged in and checked the address with `ip -4 a`:

![wazuh-srv address](../screenshots/05-wazuh-srv-ip.png)

## 5. Installing Wazuh

The Hyper-V console window can't paste, so I connected from PowerShell on the host over SSH:

```
ssh <USER>@<SERVER-IP>
```

Then I ran the all-in-one installation assistant from the official Wazuh quickstart (documentation.wazuh.com/current/quickstart.html):

```
curl -sO https://packages.wazuh.com/production/5.x/installation-assistant/wazuh-install-5.0.0.sh && sudo bash ./wazuh-install-5.0.0.sh -a -id
```

At the end it prints the `admin` password. Then I opened `https://<SERVER-IP>` in a browser on the host, accepted the self-signed certificate warning, and logged in:

![Wazuh dashboard after first login](../screenshots/06-wazuh-dashboard.png)

## 6. Windows endpoint VM (`win-target`)

I downloaded Windows 10 using Microsoft's Media Creation Tool (microsoft.com/software-download/windows10, "Create installation media for another PC" → ISO file). I didn't use an unofficial ISO, because it could be tampered with.

**VM settings:**

| Setting | Value |
|---|---|
| Generation | 2 |
| Memory | 3072 MB, Dynamic Memory off |
| Network | Default Switch |
| Disk | 40 GB |
| Processors | 2 |
| Secure Boot template | Microsoft Windows (default) |

![New VM wizard summary](../screenshots/07-win-target-vm-wizard.png)

**Windows setup:** "I don't have a product key" → Windows 10 Pro → Custom install → "Set up for personal use" → an offline (local) account named `labuser` → every privacy option turned off.

![Windows setup](../screenshots/08-windows-setup.png)

`ipconfig` inside the VM showed it on the same Default Switch network as wazuh-srv, with the DNS suffix `mshome.net`:

![win-target ipconfig](../screenshots/10-win-target-ipconfig.png)

## 7. Enrolling the Wazuh agent

In the Wazuh dashboard: **Deploy new agent**.

- **Server address:** `wazuh-srv`. I used the hostname instead of the IP, because the IP changes (see troubleshooting). It's also the name in the manager's certificate.
- **Enrollment token:** Generate token (default 1-day lifetime). The token works like a temporary password, so I never shared it.
- **Verify the manager certificate:** left on.
- **Agent name:** `win-target`

![Deploy new agent](../screenshots/09-deploy-agent.png)

The dashboard generated a PowerShell command like this one, with my token in it:

```
Invoke-WebRequest -Uri https://packages.wazuh.com/production/5.x/windows/wazuh-agent-5.0.0.msi -OutFile $env:tmp\wazuh-agent-5.0.0.msi; msiexec.exe /i $env:tmp\wazuh-agent-5.0.0.msi /q WAZUH_ENROLLMENT_TOKEN='<ENROLLMENT-TOKEN>' WAZUH_AGENT_NAME='win-target' | Out-Null; if ($LASTEXITCODE -ne 0) { Write-Error "The installation failed with exit code $LASTEXITCODE." }
```

Pasting into the VM window didn't work, so I ran it through PowerShell Direct from the host (see troubleshooting). I followed it with the start command the dashboard showed. A minute later the agent showed as **active**:

![Agent active](../screenshots/11-agent-active.png)

## 8. Checkpoints

I took Hyper-V checkpoints of win-target so I can roll it back: `clean windows` (fresh install) and `agent installed` (agent enrolled and working). Hyper-V also made an automatic checkpoint when the VM was created.

![Checkpoints and both VMs running](../screenshots/14-checkpoints.png)
