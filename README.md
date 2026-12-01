# SOC-Alert-Monitoring-Log-Correlation-Lab

A home-lab Security Operations Center (SOC) built with Wazuh SIEM, Sysmon, and Suricata IDS. Simulated attacks from a Kali Linux machine are detected, correlated across network and endpoint logs, and investigated using a step-by-step triage workflow.

**Lab disclaimer**: All attacks were run inside an isolated VirtualBox host-only network on machines I own. Nothing here targets real systems. Do not run these techniques against systems you do not have permission to test.

**Project Highlights**
Deployed Wazuh SIEM with Windows and network monitoring.
Collected endpoint telemetry using Sysmon and network alerts using Suricata.
Detected key stages of an attack lifecycle:
Reconnaissance
Credential attacks
Execution
Persistence
Account manipulation
Mapped detections to the MITRE ATT&CK Framework.
Built an incident timeline and followed a structured SOC triage process.


**Environment**
Kali Linux (Attacker)
Ubuntu Server (Wazuh Manager, Indexer, Dashboard, Suricata)
Windows 11 (Wazuh Agent, Sysmon, Suricata)\
**Detection Scenarios**\
**1. Network Reconnaissance**\
Activity: Nmap vulnerability scan from Kali.\
Detection: Suricata ET SCAN alerts ingested by Wazuh.\
Outcome: Identified early-stage reconnaissance activity.\
**2. Failed Login Attempts**\
Activity: Multiple incorrect Windows login attempts.\
Detection: Windows Event ID 4625 forwarded to Wazuh.\
Outcome: Demonstrated detection of potential password-guessing activity.\
**3. Suspicious PowerShell Execution**\
Activity: PowerShell launched with Execution Policy Bypass.\
Detection: Sysmon Event ID 1 and Wazuh PowerShell alerts.\
Outcome: Captured potentially malicious script execution.\
**4. Service Creation (Persistence)**\
Activity: Created a test Windows service using sc create.\
Detection: Windows Event ID 7045.\
Outcome: Demonstrated detection of persistence attempts.\
**5. User Account Creation**\
Activity: Created a local user account named hacker.\
Detection: Windows Event ID 4722 detected by Wazuh.\
Outcome: Demonstrated detection of unauthorized account activity.

**Correlation & Investigation**

Individually, these alerts may appear low priority. Correlated together, they form a clear attack chain against the same host:

Reconnaissance → Failed Logins → PowerShell Execution → Service Creation → Account Creation

This workflow demonstrates how SIEM correlation helps analysts identify suspicious activity and escalate potential compromises.

**Analyst Workflow**\
Review alert details and source.\
Validate affected users, hosts, and processes.\
Correlate related events into a timeline.\
Assign severity and determine impact.\
Initiate response actions such as account disabling, service removal, and host isolation.

**Key Takeaways**\
Centralized monitoring with Wazuh SIEM.\
Enhanced visibility using Sysmon and Suricata.\
Event correlation provides valuable attack context.\
Practical application of MITRE ATT&CK and SOC triage workflows.

