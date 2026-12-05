# Suricata + Wazuh Log Collection

## Project Overview

This lab documents configuring Suricata on a Linux virtual machine and configuring the Wazuh agent to read Suricata's EVE JSON log. The goal was to understand how network security monitoring events can be collected centrally for SOC visibility.

## Tools and Environment

- Suricata
- Emerging Threats rule set
- Wazuh agent
- Linux terminal
- Ubuntu-based virtual lab environment
- Network interface configured in the Suricata YAML file: `enp0s3`

## Work Documented

1. Added the OISF stable package repository and installed Suricata.
2. Downloaded and extracted the Emerging Threats rules archive used in the lab.
3. Placed the rule files in the Suricata rules directory.
4. Edited `suricata.yaml` to set the lab network configuration, rule path, rule-file loading, statistics setting and AF-PACKET interface.
5. Restarted the Suricata service after configuration.
6. Edited the Wazuh agent configuration (`ossec.conf`) to monitor `/var/log/suricata/eve.json` as JSON log input.
7. Restarted the Wazuh agent after the log-collection configuration change.

## Data Flow

```text
Network traffic
     |
     v
Suricata
     |
     v
EVE JSON log
/var/log/suricata/eve.json
     |
     v
Wazuh agent
     |
     v
Wazuh manager / dashboard
```

## SOC Concepts Practised

- Network Security Monitoring (NSM)
- Signature-based network inspection
- Rule-file configuration
- JSON event logging
- Forwarding endpoint log data to a central monitoring platform
- Understanding the difference between log collection and alert generation

## Important Validation Boundary

Configuring the Wazuh agent to read the EVE JSON file is a log-collection step. It does **not by itself prove** that Suricata events were successfully received in the Wazuh dashboard or that Wazuh generated alerts from them.

This documentation records the installation and configuration steps performed. Dashboard ingestion and alert-generation results are not claimed here without supporting verification evidence.

## Configuration Note

One of the recorded setup commands applied very permissive `777` permissions to rule files. This is documented as part of the lab history, not recommended as a secure production setting. File permissions should follow least privilege and the requirements of the Suricata service.

## Learning Outcome

This exercise helped me understand the relationship between a Network Intrusion Detection System (NIDS), its event log, an endpoint agent and centralized SIEM monitoring.

## Evidence

Screenshots and additional validation evidence will be added when the original lab captures are available in the repository.
