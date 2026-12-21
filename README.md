# SOC Analyst Home Lab

A hands-on cybersecurity portfolio documenting practical work in endpoint monitoring, network intrusion detection, log collection and event review.

**Career focus:** Entry-level SOC Analyst (L1) | Junior Security Analyst

## Lab architecture

```mermaid
flowchart LR
  W[Windows 11 endpoint / Sysmon] -->|Endpoint events| M[Wazuh manager on Ubuntu]
  K[Kali Linux agent] -->|Agent events| M
  N[Nmap test activity] --> S[Suricata IDS on Kali]
  S --> E[Suricata EVE JSON]
  E --> K
  M --> D[Wazuh Dashboard / Discover]
```

The diagram shows the documented components and intended telemetry flow. It does not claim that every integration or end-to-end route has been re-tested.

## Evidence highlights

![Wazuh agent status](01-Wazuh-Installation/screenshots/01-wazuh-agents-status.png)

![Suricata Nmap detection](02-Suricata-Wazuh-Integration/evidence/nmap-scan-detected-by-suricata.png)

![Windows CIS assessment](07-Windows-CIS-Assessment/evidence/cis-assessment-results.png)

![Sysmon events in Wazuh](04-Sysmon-Wazuh/evidence/sysmon-threat-hunting-events.png)

![Suricata event log evidence](02-Suricata-Wazuh-Integration/evidence/logs-generated-by-agent.png)

## Additional practical work

- [Sysmon events in Wazuh](./04-Sysmon-Wazuh/README.md)
- [File Integrity Monitoring with Wazuh](./05-File-Integrity-Monitoring/README.md)
- [Wazuh alert ticketing with Jira](./06-Jira-Alert-Ticketing/README.md)
- [Windows 11 CIS assessment](./07-Windows-CIS-Assessment/README.md)

These sections include only details supported by the available notes and screenshots. Some original screenshots are not copied because they need a privacy review or a cleaner retake.

## Projects

### 01. Wazuh Installation and Endpoint Monitoring

Set up a Wazuh monitoring environment, connected Windows 11 and Kali Linux agents, and checked their connectivity in the Wazuh dashboard.

[View project documentation and evidence](./01-Wazuh-Installation/README.md)

### 02. Suricata Network Detection with Wazuh Log Visibility

Ran Nmap on the same Kali Linux machine where Suricata was installed, then reviewed the resulting Suricata events in Wazuh Discover. The project documents EVE JSON log collection through the Wazuh agent.

[View project documentation and screenshots](./02-Suricata-Wazuh-Integration/README.md)

**Lab details:** Ubuntu VM hosting the Wazuh manager/dashboard and a Kali Linux VM running the Wazuh agent and Suricata 8.0.8. The lab used the EVE JSON log at `/var/log/suricata/eve.json`. The documented local rules include an ICMP test signature (`sid:1000001`) and an Nmap SYN signature (`sid:1000002`). Private lab IP addresses are omitted from this public README. The project documentation distinguishes detection from traffic blocking.


### 03. Nmap Alert Investigation Report

An evidence-based initial triage report documenting the Nmap SYN-scan signature, observed event fields, assessment, limitations and recommended follow-up investigation steps.

[View alert investigation report](./03-Nmap-Alert-Investigation/README.md)

## Tools and technologies

- **SIEM and centralized monitoring:** Wazuh
- **Network intrusion detection:** Suricata
- **Network reconnaissance and test traffic:** Nmap
- **Operating systems:** Kali Linux, Ubuntu Linux, Windows 11
- **Virtualization:** Oracle VirtualBox
- **Log format:** Suricata EVE JSON

## Skills practised

- Linux security-tool deployment and configuration
- Endpoint agent setup and connectivity checks
- Network reconnaissance fundamentals
- IDS event review and log filtering
- JSON log collection through a Wazuh agent
- Reviewing event signatures, IP addresses, protocols, severity and action
- Initial alert triage and evidence-based reporting
- Distinguishing detection from prevention/blocking

## Related investigation

For the Splunk and Windows event investigation, see the [SOC Investigation Portfolio](https://github.com/Prajval-3/SOC-Investigation).

## About this portfolio

This repository records practical learning and is intended to demonstrate foundational SOC skills through documented lab work and screenshots. It does not claim professional SOC experience. Project findings are limited to what is visible in the lab evidence; commands, alerts and outcomes are not added unless supported by the work performed.
