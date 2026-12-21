# Suricata Network Detection with Wazuh Log Visibility

## Project overview

This practical documents a network-monitoring workflow using Nmap and Suricata on the same Kali Linux agent, with Wazuh Discover used to review the resulting Suricata events.

**Tools:** Kali Linux, Suricata, Nmap, Wazuh agent, Wazuh manager/dashboard, Oracle VirtualBox  
**Focus:** Network intrusion detection, event review, log filtering and SIEM visibility

## Lab workflow

1. Deployed Suricata on the Kali Linux agent.
2. Ran Nmap from that same Kali Linux machine to generate test traffic toward another lab endpoint.
3. Configured Suricata to monitor the lab network interface.
4. Configured the Wazuh agent on the Kali Linux machine to collect Suricata EVE JSON from `/var/log/suricata/eve.json`.
5. Opened Wazuh Discover and filtered the relevant events using `manager.name: ubuntu` and `rule.groups: suricata`.
6. Reviewed the Nmap SYN-scan detection and ICMP events.

## Evidence-based findings

The following details are taken from the Wazuh Discover screenshots included below.

### 1. Nmap SYN-scan detection

| Field | Value visible in screenshot |
|---|---|
| Manager | `ubuntu` |
| Agent name | `Llinux1` (as displayed) |
| Agent ID | `002` |
| Agent IP | `REDACTED (private lab address)` |
| Event type | `alert` |
| Signature | `NMAP SYN scan detected` |
| Signature ID / revision / GID | `1000002 / 2 / 1` |
| Severity | `3` |
| Action | `allowed` |
| Source IP | `REDACTED (private lab address)` |
| Destination IP | `REDACTED (private lab address)` |
| Protocol / interface | `TCP / eth0` |

The user confirmed that Nmap was run on the same Kali Linux machine where Suricata was installed. The source shown in the original screenshot matches the Wazuh agent; the private address is redacted in this public copy.

The Discover view displayed **1,018 hits** for the selected 24-hour range and the manager/Suricata filters. This is the number of matching events in that view, not the number of Nmap scans.

**Triage note:** The signature identifies SYN-scan activity. The event action is `allowed`; the evidence shows detection and recording, not that Suricata blocked the traffic.

### 2. ICMP events

The second screenshot shows **9 hits** for the selected manager and Suricata-group filters. Visible details include:

- Protocol: `ICMP`
- ICMP types: `0` and `8`
- Lab endpoints: two private lab addresses (values redacted)
- Agent: `Llinux1`, ID `002`; private IP redacted
- Severity: `3`
- Action: `allowed`

These records show ICMP events between the two lab addresses. The screenshot does not establish packet loss or a connectivity failure.

## Configuration details and evidence gaps

The retained notes identify the Suricata EVE JSON file as `/var/log/suricata/eve.json` and the monitored interface as `eth0`. The Wazuh Discover evidence shows the Nmap signature ID `1000002` (revision `2`, GID `1`) and severity `3`; the root project notes also identify an ICMP test signature with SID `1000001`.

The original `local.rules` file and a complete copy of the Wazuh agent's `<localfile>` configuration are not present in the retained public evidence. For that reason, this README records the observed signature identifiers and log path but does not reconstruct the exact rule body or claim an exact configuration block. The exact Nmap command is also not visible in the retained screenshot.

## Lab network and event flow

Nmap and Suricata ran on the same Kali Linux machine. The diagram below separates the network traffic path from the log-forwarding path.

```mermaid
flowchart TD
    subgraph K["Kali Linux agent — private IP redacted"]
        N["Nmap<br/>Generates test traffic"]
        S["Suricata IDS<br/>Monitors eth0"]
        E["Suricata EVE JSON<br/>/var/log/suricata/eve.json"]
        A["Wazuh agent<br/>Collects JSON events"]
        N -->|"Local test activity"| S
        S --> E --> A
    end

    T["Other lab endpoint<br/>private IP redacted"]
    N -->|"TCP scan traffic over lab network"| T
    T -. "Network traffic observed on monitored interface" .-> S

    A -->|"Forwards collected events"| M["Wazuh manager<br/>ubuntu"]
    M --> D["Wazuh Dashboard / Discover<br/>Filter: rule.groups: suricata"]
```

The target endpoint's operating system and role are not identified in the available screenshot, so they are intentionally left unspecified.

## Screenshot evidence

### Nmap SYN-scan detection in Wazuh

![Wazuh Discover showing the Nmap SYN-scan detection](evidence/Nmap%20scan%20detected%20by%20suricata.png)

### Suricata network events collected and visible in Wazuh

![Wazuh Discover showing Suricata network events](evidence/logs%20generated%20by%20agent.png)

## What I practised

- Deploying Suricata on a Linux agent.
- Running Nmap from the same Kali Linux machine where Suricata was installed.
- Configuring the monitored lab network interface.
- Filtering Wazuh Discover events by manager and Suricata rule group.
- Reading event signatures, source/destination IPs, protocol, severity and action.
- Distinguishing a detected event from a blocked connection.
- Separating Suricata network events from Wazuh Security Configuration Assessment findings.

## Accuracy notes

- The screenshots do not show the exact Nmap command line, so no command or scan flags are claimed.
- Private lab IP addresses are redacted in this public copy.
- The event action is `allowed`; this project does not claim Suricata blocked the scan.
- A separate Wazuh Security Configuration Assessment/CIS benchmark screenshot was reviewed during the lab, but it is not a Suricata network alert and is not included as evidence in this project's screenshot section.
- Hit counts depend on the selected time range and filters and may change.

## Learning outcome

I practised running test network activity from the same Kali Linux machine where Suricata was deployed, reviewing the resulting detection in Wazuh Discover, and tracing the event-collection path from the Suricata EVE JSON log through the Wazuh agent to the manager. The evidence demonstrates an Nmap SYN-scan signature and ICMP events associated with the lab endpoints. This is a learning lab, not a claim of professional SOC experience.
