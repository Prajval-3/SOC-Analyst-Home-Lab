# Alert Investigation Report: Nmap SYN Scan Detected

## 1. Case summary

| Field | Evidence from the lab screenshot |
|---|---|
| Detection name | `NMAP SYN scan detected` |
| Detection source | Suricata event visible in Wazuh Discover |
| Manager | `ubuntu` |
| Agent name | `Llinux1` (as displayed) |
| Agent ID | `002` |
| Agent IP | `REDACTED (private lab address)` |
| Source IP | `REDACTED (private lab address)` |
| Destination IP | `REDACTED (private lab address)` |
| Protocol | TCP |
| Severity | `3` |
| Action | `allowed` |
| Signature ID / revision / GID | `1000002 / 2 / 1` |

**Evidence location:** [Suricata project screenshots](../02-Suricata-Wazuh-Integration/evidence/)

## 2. Alert overview

The Wazuh Discover screenshot shows a Suricata event with the signature `NMAP SYN scan detected`. The event identifies TCP SYN-scan activity from the Kali lab agent toward another private lab endpoint. The original private addresses are redacted in this public copy.

The user confirmed that Nmap was run on the same Kali Linux machine where Suricata was installed. The screenshot lists the Kali lab agent as the source; its private IP is redacted here. The destination is another lab endpoint; its operating system and role are not identified in the available evidence.

The screenshot shows the event action as `allowed`. Therefore, this evidence supports that the activity was detected and recorded; it does not show that the traffic was blocked.

## 3. Evidence reviewed

The investigation is based on the following visible information in the lab screenshots:

- Wazuh Discover was filtered for manager `ubuntu` and rule group `suricata`.
- The Nmap-related signature was displayed as `NMAP SYN scan detected`.
- The event fields showed TCP, source and destination IP addresses, severity `3`, and action `allowed`.
- A separate screenshot showed ICMP events between the same two lab addresses. Those events are recorded separately and are not treated as proof of the Nmap scan itself.

The Discover view displayed 1,018 matching hits for the selected 24-hour time range and filters. This is a dashboard result count for that view, not a count of Nmap scans or confirmed malicious events.

## 4. Initial SOC assessment

**Assessment: Network scanning activity detected; intent not established.**

A SYN-scan signature can indicate host or service discovery. In this lab, Nmap-generated test traffic was run from the Kali Linux machine hosting Suricata. The screenshot supports that the source was the Kali lab host, but does not independently establish the authorization status of the activity.

The event action is `allowed`, so the screenshot does not demonstrate prevention or blocking.

## 5. Recommended investigation steps

These are recommended next steps for an analyst; they are not claimed as completed actions in this lab.

1. **Validate the source:** Confirm that the Nmap activity from the Kali Linux host was expected and authorized.
2. **Confirm the target:** Identify the destination lab system and whether it was an intended scan target.
3. **Review the time window:** Examine surrounding Suricata and Wazuh events to establish whether the activity was isolated or part of a wider sequence.
4. **Inspect available event details:** If the underlying records contain them, review destination ports, packet counts, TCP flags and timestamps. The screenshot does not provide the exact Nmap command or scan flags.
5. **Correlate endpoint activity:** Check relevant host and network logs for related activity, using the available evidence and the organization's procedures.
6. **Determine disposition:** Record whether the activity was authorized, suspicious, or remains undetermined. Escalate according to the organization's incident-handling process if corroborating evidence indicates risk.

## 6. Limitations and accuracy notes

- The screenshots do not show the exact Nmap command line, scan flags, or a complete packet capture.
- No exact event timestamp or destination-port list is asserted in this report.
- The action shown is `allowed`; this report does not claim that Suricata blocked the traffic.
- The severity value `3` is reproduced from the screenshot and is not independently interpreted as a business-impact rating.
- The 1,018-hit count depends on the selected dashboard time range and filters.
- The separate Wazuh Security Configuration Assessment/CIS benchmark result is not part of this Nmap alert investigation.
- The destination endpoint's operating system and role are not established by the evidence.
- The report documents a learning lab and does not claim a real-world incident or professional SOC response.

## 7. Investigation conclusion

The lab evidence demonstrates that Suricata generated an Nmap SYN-scan detection event that was visible in Wazuh Discover. Nmap was run on the same Kali Linux machine where Suricata was installed. The event included source and destination IP addresses, TCP protocol, severity `3`, and action `allowed`.

The alert was observed and its key fields reviewed. Whether the activity should be treated as benign or malicious depends on authorization and further contextual investigation; the available screenshot evidence alone is not sufficient to make that determination.

## 8. Skills practised

- Reviewing an IDS detection in a SIEM dashboard
- Extracting key alert fields
- Distinguishing detection from blocking
- Writing an evidence-based initial triage assessment
- Identifying investigation gaps and appropriate follow-up checks
- Documenting findings without overstating what the evidence proves
