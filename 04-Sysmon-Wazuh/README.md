# Sysmon Events in Wazuh

## What I documented

I configured Windows Sysmon telemetry to be collected by the Wazuh agent. The available evidence includes the Sysmon Operational event-channel configuration and Sysmon process-creation events visible in Wazuh Threat Hunting.

## Observed evidence

- A screenshot records the Wazuh agent configuration for the Sysmon Operational event channel.
- Sysmon events, including Event ID 1 process creation, were visible in Wazuh Threat Hunting.
- A Wazuh manager/rules update screenshot records a successful manager restart and healthy service.

## Screenshot evidence

![Sysmon events in Wazuh Threat Hunting](evidence/sysmon-threat-hunting-events.png)

## SOC L1 relevance

I can use process-creation telemetry to review image paths, command lines, parent processes, users and timestamps. A single event is a lead; I need surrounding events and endpoint context before deciding whether activity is malicious.

## Evidence limitations

The exact Windows Sysmon installation command, full Sysmon XML configuration and complete Wazuh agent configuration are not reproduced here because the public screenshots and notes do not provide a complete, verified copy. I do not claim a specific Sysmon rule set or full detection coverage.
