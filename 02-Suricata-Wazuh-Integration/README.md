# Suricata Network Detection with Wazuh Log Visibility

## Project overview

This practical documents a network-monitoring workflow using Suricata on a Kali Linux agent, Nmap-generated test traffic, and Wazuh Discover to review Suricata events.

**Tools:** Kali Linux, Suricata, Nmap, Wazuh agent, Wazuh dashboard, Oracle VirtualBox  
**Focus:** Network intrusion detection, event review, log filtering and SIEM visibility

## Lab workflow

1. Deployed Suricata on the Kali Linux agent.
2. Configured Suricata for the lab network and selected interface.
3. Used Nmap-generated network activity as test traffic.
4. Configured the Wazuh agent to collect Suricata EVE JSON from `/var/log/suricata/eve.json`.
5. Opened Wazuh Discover and filtered the relevant alerts using `manager.name: ubuntu` and `rule.groups: suricata`.
6. Reviewed the Nmap SYN-scan detection and ICMP events.

## Evidence-based findings

The following details are taken from the Wazuh Discover screenshots included below.

### 1. Nmap SYN-scan detection

| Field | Value visible in screenshot |
|---|---|
| Manager | `ubuntu` |
| Agent name | `Llinux1` (as displayed) |
| Agent ID | `002` |
| Agent IP | `192.168.0.103` |
| Event type | `alert` |
| Signature | `NMAP SYN scan detected` |
| Signature ID / revision / GID | `1000002 / 2 / 1` |
| Severity | `3` |
| Action | `allowed` |
| Source IP | `192.168.0.103` |
| Destination IP | `192.168.0.102` |
| Protocol / interface | `TCP / eth0` |

The Discover view displayed **1,018 hits** for the selected 24-hour range and the manager/Suricata filters. This is the number of matching events in that view, not the number of Nmap scans.

**Triage note:** The signature identifies SYN-scan activity. The event action is `allowed`; the evidence shows detection and recording, not that Suricata blocked the traffic.

### 2. ICMP events

The second screenshot shows **9 hits** for the selected manager and Suricata-group filters. Visible details include:

- Protocol: `ICMP`
- ICMP types: `0` and `8`
- Lab endpoints: `192.168.0.102` and `192.168.0.103`
- Agent: `Llinux1`, ID `002`, IP `192.168.0.103`
- Severity: `3`
- Action: `allowed`

These records show ICMP events between the two lab addresses. The screenshot does not establish packet loss or a connectivity failure.

## Event flow

```text
Nmap-generated test traffic
          |
          v
Kali Linux network interface
          |
          v
       Suricata
          |
          v
Suricata EVE JSON event log
/var/log/suricata/eve.json
          |
          v
       Wazuh agent
          |
          v
     Wazuh manager
          |
          v
 Wazuh Discover / alerts index
          |
          v
Filter: rule.groups: suricata
Review: signature, IPs, protocol, severity, action
```

## Screenshot evidence

### Nmap SYN-scan detection in Wazuh

![Wazuh Discover showing the Nmap SYN-scan detection](evidence/Nmap%20scan%20detected%20by%20suricata.png)

### Suricata network events collected and visible in Wazuh

![Wazuh Discover showing Suricata network events](evidence/logs%20generated%20by%20agent.png)

## What I practised

- Deploying Suricata on a Linux agent.
- Configuring the monitored lab network and interface.
- Generating test network activity with Nmap.
- Filtering Wazuh Discover events by manager and Suricata rule group.
- Reading event signatures, source/destination IPs, protocol, severity and action.
- Distinguishing a detected event from a blocked connection.
- Separating Suricata network events from Wazuh Security Configuration Assessment findings.

## Accuracy notes

- The screenshots do not show the exact Nmap command line, so no command or scan flags are claimed.
- The private lab addresses shown are `192.168.0.102` and `192.168.0.103`.
- The event action is `allowed`; this project does not claim Suricata blocked the scan.
- A separate Wazuh Security Configuration Assessment/CIS benchmark screenshot was reviewed during the lab, but it is not a Suricata network alert and is not included as evidence in this project's screenshot section.
- Hit counts depend on the selected time range and filters and may change.

## Learning outcome

I practised following network activity from a test action through Suricata detection and into Wazuh Discover, then reviewing the event fields relevant to an initial SOC investigation. The evidence demonstrates an Nmap SYN-scan signature and ICMP events associated with the lab endpoints. This is a learning lab, not a claim of professional SOC experience.
