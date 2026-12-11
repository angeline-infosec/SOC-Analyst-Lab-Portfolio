# SOC-Analyst-Lab-Portfolio


<div style="display: flex; gap: 10px;">
  <img width="200" alt="image" src="https://github.com/user-attachments/assets/e8f1d8d1-799d-4b84-ba61-3f1a3172b0ac" />
  <img width="200" alt="image" src="https://github.com/user-attachments/assets/70cfe939-9c77-4ac6-9659-ad87271ea585" />
  <img width="200" alt="image" src="https://github.com/user-attachments/assets/92ab5dd6-2611-4984-b03c-1ffea2860bc9" />
  <img width="200" alt="image" src="https://github.com/user-attachments/assets/6ece9091-e739-4c94-b4f7-8685e611d11c" />
</div>



## Overview

This repository contains a collection of hands-on Security Operations Center (SOC) investigations performed across multiple cybersecurity training platforms, including LetsDefend, CyberDefenders, TryHackMe, and Hack The Box.

The objective of this portfolio is to demonstrate practical SOC analyst skills such as alert triage, log analysis, incident investigation, and evidence-based decision making.

## Contents

-  [EDR Investigation Labs](https://github.com/angeline-infosec/SOC-Analyst-Lab-Portfolio/tree/main/EDR-Investigation-Labs)
     - [TryHackMe – Introduction to EDR](https://tryhackme.com/room/introductiontoedrs) – Endpoint telemetry analysis, process tree investigation, behavioral detections, and SOC alert triage
 
- [Investigating Windows](https://github.com/angeline-infosec/SOC-Analyst-Lab-Portfolio/tree/main/Investigating-Windows)
     - [TryHackMe - Investigating Windows](https://tryhackme.com/room/investigatingwindows) - A practical SOC-style Windows forensic investigation of a compromised server; Event Log analysis, persistence detection, credential dumping, C2 identification, and IOC extraction
 
- [Introduction to SIEM](https://github.com/angeline-infosec/SOC-Analyst-Lab-Portfolio/tree/main/Introduction-to-SIEM)
     -  [TryHackMe: Introduction to SIEM](https://tryhackme.com/room/introtosiem): log sources, normalization, and detection rules, ending with a Splunk investigation of a cryptominer alert classified as a true positive
 
-  [Windows Logging for SOC](https://github.com/angeline-infosec/SOC-Analyst-Lab-Portfolio/tree/main/Windows-Logging-for-SOC)
    -  [TryHackMe: Windows Logging for SOC](https://tryhackme.com/room/windowsloggingforsoc): reconstructed a brute force, RDP login, and backdoor account from Security logs, and a malicious download with persistence and C2 from Sysmon, plus PowerShell history review

-  [AI Agent Security](https://github.com/angeline-infosec/SOC-Analyst-Lab-Portfolio/tree/main/AI-Agent-Security)
     -  [TryHackMe: Agentic Security Monitoring](https://github.com/angeline-infosec/SOC-Analyst-Lab-Portfolio/blob/main/AI-Agent-Security/Agentic%20Security%20Monitoring.md): baselined AI agent behaviour from audit logs, checked actions against requests and approvals, and investigated unauthorised log exports
    -  [TryHackMe: Agentory](https://github.com/angeline-infosec/SOC-Analyst-Lab-Portfolio/blob/main/AI-Agent-Security/Agentory.md): reviewed eight AI agents from their configuration, mapped where outside text is trusted too far, and showed how an email changed an agent's action
    -  [TryHackMe: Sched-yule Conflict](https://github.com/angeline-infosec/SOC-Analyst-Lab-Portfolio/blob/main/AI-Agent-Security/Prompt%20Injection%3A%20Sched-yule%20conflict.md): Prompt injection against an autonomous AI agent.
 
-   [It's Downtime](https://github.com/angeline-infosec/SOC-Analyst-Lab-Portfolio/tree/main/It's-Downtime!)
     -  [TryHackMe: <event name>](<link>): <one line, e.g. blue team CTF event with the tasks you completed>  
       

## Key Skills Demonstrated

- SOC alert investigation and triage
- Windows forensic investigation
- Endpoint security investigation
- Event Log analysis (Security, System logs)
- Process tree analysis
- Persistence mechanism detection
- Credential dumping identification
- Privilege escalation detection
- Threat detection analysis
- IOC identification and extraction
- Threat intelligence analysis
- Network connection investigation
- Behavioral detection analysis
- Log analysis
- MITRE ATT&CK mapping
- Incident response concepts
- Writing structured SOC investigation reports
  

## Investigation Methodology

Each investigation follows a structured SOC reporting format:

                 Who – User or system involved
                 What – Suspicious activity observed
                 When – Timeline of events
                 Where – Affected systems, IPs, or domains
                 Why – Analytical reasoning and final assessment


Additional investigation components may include:

- Process tree analysis
  
- Endpoint telemetry analysis
  
- Indicators of Compromise (IOCs)
  
- MITRE ATT&CK mapping
  
- Threat intelligence enrichment
  
- Detection analysis
  
- Final verdict (Malicious / Suspicious / Benign)


## Tools & Technologies

### Security Platforms

* Endpoint Detection & Response (EDR)
* SIEM platforms
* Threat Intelligence sources
* Simulated SOC environments (TryHackMe, CyberDefenders, LetsDefend)

Investigation & Analysis

* Process tree analysis
* Endpoint telemetry analysis
* IOC investigation
* Behavioral detection analysis
* MITRE ATT&CK framework mapping

Endpoint & Network Visibility

* Windows Event Viewer (Event IDs: 4624, 4672, and others)
* Task Scheduler - persistence mechanism analysis
* Registry Editor - startup entry and run key investigation
* Windows Firewall - inbound rule and port auditing
* Command Prompt - local group enumeration, user auditing, network state
* Endpoint telemetry
* Network connection analysis


## Purpose

This portfolio is designed to simulate real SOC workflows and demonstrate my ability to:

-> Analyze security alerts

-> Investigate suspicious activity

-> Correlate events across multiple data sources

-> Identify malicious behaviors and attack chains

-> Perform detection triage and analysis

-> Communicate findings clearly and concisely



This repository is actively maintained with new investigations and improved analysis techniques as my skills develop.

---

## Contents






