# My Wazuh SIEM Home Lab: File Monitoring & Brute Force Detection

## About This Project
I built this lab to practice monitoring a Windows machine using Wazuh SIEM installed on an Ubuntu Server. My main goal was to learn how to detect unauthorized file changes and catch brute force login attempts, then set up an automatic firewall rule to block the attacker.

## Lab Setup
- **Wazuh Server:** Ubuntu Server (192.168.56.101)
- **Target Machine:** Windows 10/11 (192.168.56.1)
- **Network:** VirtualBox Host-Only network

---

## Step 1: Connecting the Windows Agent
First, I made sure all Wazuh services (manager, indexer, dashboard) were running on Ubuntu and connected my Windows machine as an agent. Here is the dashboard showing the agent is active

---

## Step 2: Testing File Integrity Monitoring (FIM)
Next, I set up FIM to watch a folder on my Windows machine. I tried creating, editing, moving, and deleting some files to see if Wazuh would catch them. The dashboard showed all the changes with the exact file paths and time
---

## Step 3: Simulating a Brute Force Attack
To test how Wazuh detects password guessing attacks, I used `smbclient` from my Ubuntu machine to send 10 wrong login attempts to the Windows machine:

```bash
for i in {1..10}; do smbclient //192.168.56.1/IPC\(-U TestUser\%WrongPass\)i 2>/dev/null; done
```

The Windows machine logged these as Event ID 4625, and Wazuh triggered two alerts:
- **Rule 60122:** Logon Failure (bad password or unknown user)
- **Rule 60204:** Multiple Windows Logon Failures (Level 10)


## Step 4: Checking the Alert Details
I opened the alert details in the dashboard to check the logs and confirm the attack came from the Ubuntu IP (192.168.56.101) under MITRE ATT&CK T1110.


## Step 5: Setting Up Auto-Block (Active Response)
Finally, I wanted Wazuh to automatically block the attacking IP instead of just alerting me. I edited `/var/ossec/etc/ossec.conf` on Ubuntu and added this Active Response configuration using Windows Firewall (`netsh`) to block the IP for 60 seconds when Rule 60204 triggers:

```xml
<active-response>
  <command>netsh</command>
  <location>local</location>
  <rules_id>60204</rules_id>
  <timeout>60</timeout>
</active-response>
```
