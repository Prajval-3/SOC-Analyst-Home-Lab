# Suricata Network Detection with Wazuh Log Visibility

## Project overview
This practical demonstrates a lab workflow in which Suricata monitors traffic on the Kali Linux agent, Nmap-generated traffic is used for testing, and Suricata events are reviewed in Wazuh Discover.

**Tools:** Kali Linux, Suricata, Nmap, Wazuh agent, Wazuh dashboard, VirtualBox  
**Focus:** Network intrusion detection, event triage, log filtering and SIEM visibility

## Lab workflow
1. Deployed Suricata on the Kali Linux agent.
2. Configured Suricata for the lab network and selected interface.
3. Used Nmap-generated network activity as test traffic.
4. Configured the Wazuh agent to collect Suricata EVE JSON at `/var/log/suricata/eve.json`.
5. Opened Wazuh Discover and filtered `wazuh-alerts-*` using `manager.name: ubuntu` and `rule.groups: suricata`.
6. Reviewed network events, including an Nmap SYN-scan detection and ICMP events.

## Evidence-based findings

The values below are transcribed from the uploaded Wazuh Discover screenshots.

### 1. Nmap SYN scan detection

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
| Source IP / port | `192.168.0.103:35426` |
| Destination IP | `192.168.0.102` |
| Destination port | `1082` in one visible event; `49153` in another visible row |
| Protocol / interface | `TCP / eth0` |
| Visible event time | Dec 4, 2026 20:03:59.592 |

The Discover view reports **1,018 hits** for the selected 24-hour range and the displayed manager/Suricata filters. This is the total number of matching Suricata-group events in that view, not 1,018 Nmap scans.

**Triage note:** The signature identifies SYN-scan activity. The event action is `allowed`, so the evidence shows detection/recording, not that the traffic was blocked.

### 2. ICMP events

The second screenshot shows **9 hits** for the same manager and Suricata-group filters. Visible event fields include:

- Protocol: `ICMP`
- ICMP type: `0` and `8`
- Endpoints: `192.168.0.102` and `192.168.0.103`
- Agent: `Llinux1`, ID `002`, IP `192.168.0.103`
- Severity: `3`
- Action: `allowed`

ICMP type 8 is an echo request and type 0 is an echo reply. The screenshot supports that ICMP events were logged between the two lab addresses; it does not establish packet loss or a connectivity failure.

### 3. Separate Wazuh Security Configuration Assessment result

The third screenshot is **not a Suricata detection result**. It shows Wazuh rule levels 7–11 and a CIS Distribution Independent Linux benchmark summary:

- Score: `46`
- Total checks: `190`
- Passed: `83`
- Failed: `97`
- Invalid: `10`
- Policy: CIS Distribution Independent Linux Benchmark v2.0.0

This is separate endpoint security-posture evidence. It is not counted as Nmap or Suricata activity.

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
Review: signature, IPs, ports, protocol, severity, action
```

## What I practised
- Deploying Suricata on a Linux agent.
- Configuring the monitored lab network and interface.
- Generating test network activity with Nmap.
- Filtering Wazuh Discover events by manager and Suricata rule group.
- Reading signature, source/destination IP, ports, protocol, severity and action.
- Distinguishing a detected event from a blocked connection.
- Separating Suricata network events from Wazuh Security Configuration Assessment findings.

## Accuracy notes
- The screenshots do not show the exact Nmap command line, so no command or scan flags are claimed here.
- The private lab addresses shown are `192.168.0.102` and `192.168.0.103`.
- The event action is `allowed`; this project does not claim Suricata blocked the scan.
- The third screenshot is a separate CIS benchmark/SCA result, not a Suricata alert.
- Hit counts depend on the selected time range and filters and may change.

## Screenshot evidence
The three original screenshots were reviewed to prepare this evidence-based analysis. The screenshot image files are not yet present in this repository; this section will be updated with their repository paths once the original image files are committed. No recreated or sample screenshots are substituted.

## Learning outcome
I practised following network activity from a test action through Suricata detection and into Wazuh Discover, then reading the event fields needed for an initial SOC investigation. The key result is not merely installing tools: the dashboard evidence shows an Nmap SYN-scan signature and ICMP events associated with the lab endpoints.
