# Detections

Two simple attack simulations against `win-target`, what Wazuh showed for each, and how I triaged them. Both ran with the Wazuh agent active on win-target and default Wazuh rules. I didn't write any custom rules.

## Test 1: Brute-force logins (MITRE T1110 Brute Force)

**What I did:** In the win-target VM window I signed out (Ctrl+Alt+End is Ctrl+Alt+Del inside a Hyper-V VM). Then I typed the wrong password for `labuser` several times in a row at the login screen, and finally logged in with the right one.

**What Wazuh showed:** In Threat Hunting, the Top 5 Rules panel listed **"Logon failed - labuser" 9 times**, and the MITRE ATT&CK techniques panel included **Brute Force**.

**Triage:**
- All 9 failures were for the same account on the same host (`win-target`). Repeated failures against one account is the classic brute-force pattern.
- The question an analyst asks next is whether a **successful** logon for that account followed the failures. Here one did, but it was me logging in with the right password. In a real incident, a success right after a run of failures would mean the password may have been guessed.

## Test 2: Backdoor admin account (MITRE T1136 Create Account, T1098 Account Manipulation)

**What I did:** From an admin PowerShell window on the host, I opened a PowerShell Direct session into the VM and ran:

```
Enter-PSSession -VMName win-target
net user backdoor <PASSWORD> /add
net localgroup administrators backdoor /add
```

This mimics an attacker creating their own admin account to keep access.

**What Wazuh showed:**
- Rules: **"New user account created"** and **"User account backdoor modified"**
- Filtering findings on `wazuh.rule.level: medium` showed **5 hits** from win-target, all in the system-activity category, at the time I ran the commands. They included user-added-to-group, password-change and user-account events. The rule names are cut off in my screenshot.
- MITRE ATT&CK panel: **Create Account**, **Account Manipulation** and **Valid Accounts** appeared next to Brute Force.

![Medium-level findings](../screenshots/13-threat-hunting-findings.png)

![Threat Hunting overview](../screenshots/12-threat-hunting-overview.png)

**Triage:**
- A brand-new account added straight to **Administrators** is high-risk, because it means someone with admin rights is setting up persistence.
- Next I'd check **who** created it (the subject account in the event details, opened with the magnifier icon on each row), **from where**, and whether the new account was ever used to log in.

## Separating my own activity from the "attack"

The rules list also showed **"Logon failed - ?<PSDirectVMLegacy>"** once. That wasn't part of either test. It was a failed authentication from my own PowerShell Direct connection to the VM. "Configuration modified" also showed up once, and I didn't trace which of my actions caused it.

This was a useful lesson: real logs mix admin activity with attacker activity. Before escalating anything, I check the timestamps and accounts against what I know I did.

## A note on severity numbers

At first I was confused that the Threat Hunting overview showed **13 low** and **0 medium**, while the Findings tab showed **5 medium** hits. The reason was a filter: the overview still had `wazuh.rule.level: low` applied, so every card except Low counted nothing. Lesson learned: check the active filters before trusting a number on a dashboard.

![Overview with the low-level filter applied](../screenshots/16-threat-hunting-low-filter.png)

## Full picture with no filters

With the filter removed, the dashboard for the last 24 hours showed **29 Windows events** from win-target: **9 medium, 13 low and 7 informational**, with nothing high or critical.

![Overview with no filters](../screenshots/17-threat-hunting-all-findings.png)

The top rules now also included:
- **Successful user authentication - labuser** (2) and **Administrator privileges assigned at logon - labuser** (2). These are my real logins, including the one right after the wrong passwords. In a real brute-force investigation, a success right after a run of failures is exactly the thing to look for. Here I know it was me.
- **User logged out - labuser** (3), from signing out for the brute-force test.

The MITRE ATT&CK panel added **Account Access Removal** to the list (with Valid Accounts, Brute Force, Account Manipulation, Create Account and Disable or Modify Tools). I believe that one comes from deleting the backdoor account during cleanup, but I haven't opened the event to confirm it.

## Cleanup

Right after the test I deleted the account in the same PowerShell Direct session:

```
net user backdoor /delete
exit
```

![The backdoor test commands and cleanup](../screenshots/15-backdoor-commands.png)
