# Troubleshooting

Problems I ran into while building the lab, and how I got past them.

## 1. RDP rejected my login (Windows Hello PIN)

**Symptom:** I could reach the host over Tailscale, but Remote Desktop kept rejecting my Microsoft account login, even after I changed the password. The username format (`MicrosoftAccount\<EMAIL>`) was correct.

**Cause:** I normally unlock the PC with a Windows Hello PIN. When you sign in with a PIN, Windows doesn't cache the Microsoft account password locally, and RDP needs that password.

**Fix:**
1. Settings → Accounts → Sign-in options: turn **off** "Require Windows Hello sign-in for Microsoft accounts".
2. Lock the PC, choose **Sign-in options → password** (the key icon), and sign in once with the Microsoft account password, so Windows stores it.
3. Connect over RDP again with the same username and password.

After this, RDP over Tailscale worked from my laptop.

## 2. Ubuntu wouldn't boot: "The signed image's hash is not allowed (DB)"

**Symptom:** The first boot of the Generation 2 Ubuntu VM stopped at the Hyper-V boot summary with "The signed image's hash is not allowed (DB)" for the DVD drive.

![Secure Boot error](../screenshots/02-secure-boot-error.png)

**Cause:** New Gen 2 VMs use the **Microsoft Windows** Secure Boot template, which only trusts Windows boot loaders. Ubuntu's boot loader is signed through the Microsoft UEFI CA instead.

**Fix:** Turn off the VM → Settings → Security → change the Template to **Microsoft UEFI Certificate Authority** (keep Secure Boot on) → start it again. The Ubuntu installer menu then appeared.

## 3. No copy/paste into the VM: PowerShell Direct

**Symptom:** I needed to paste a long agent install command into the Windows VM, but paste didn't work in the Hyper-V console window.

**Cause:** The VM connection window starts in basic mode, which only sends keystrokes, so Ctrl+V does nothing.

**Fix:** I used **PowerShell Direct**, which opens a PowerShell session inside a VM from the Hyper-V host over the VM bus, with no network needed. From an admin PowerShell window on the host:

```
Enter-PSSession -VMName win-target
```

I logged in with the VM's local account. The prompt changed to `[win-target]: PS ...`, and from there pasting works because I'm typing in the host's own window. When I was done, `exit` closed the session.

(Enhanced Session mode, or Clipboard → Type clipboard text in the VM window, are other ways to get text into a VM.)

## 4. The Wazuh server's IP address kept changing

**Symptom:** During the Ubuntu install, wazuh-srv got one address. After the first reboot it had a different one in the same subnet.

**Cause:** The Hyper-V **Default Switch** hands out addresses with DHCP from a NAT network that Hyper-V manages, and the address can change when the VM or the host restarts.

**What I did:**
- I checked the current address with `ip -4 a` whenever I needed it for SSH or the dashboard.
- For the agent, I used the server's **hostname** (`wazuh-srv`) instead of an IP. The Default Switch gives VMs the DNS suffix `mshome.net`, so win-target can resolve the name, and it's also the name in the Wazuh manager's certificate, so certificate verification still passes. The agent enrolled and connected using the name.

A cleaner long-term fix would be a dedicated virtual switch with static addresses. That's on my improvement list.
