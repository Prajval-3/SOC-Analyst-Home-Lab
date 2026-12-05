# Suricata Network Detection and Wazuh Log Monitoring

## Project objective

This practical explores how network activity can be inspected by Suricata and how Suricata event logs can be collected by a Wazuh agent. The lab work included deploying Suricata on the Kali Linux agent, configuring the monitored lab network, and using Nmap-generated network activity as test traffic.

This is a hands-on learning lab for SOC Analyst L1 skills: network monitoring, IDS rules, event logs and centralized visibility.

## Lab components

- **Kali Linux:** agent machine where Suricata was deployed.
- **Suricata:** network intrusion detection / monitoring tool.
- **Nmap:** used to generate network reconnaissance traffic in the lab.
- **Emerging Threats rules:** rule set installed for Suricata.
- **Wazuh agent:** configured to monitor Suricata's EVE JSON log.
- **VirtualBox network:** lab network/interface configuration.

## Practical workflow

1. Installed Suricata on the Kali Linux agent.
2. Downloaded and installed the Emerging Threats rule set used in the exercise.
3. Updated Suricata configuration, including the lab network setting (HOME_NET), rule directory and network interface.
4. Started/restarted Suricata after applying the configuration.
5. Used Nmap network activity in the lab to generate traffic for monitoring.
6. Configured the Wazuh agent to read Suricata's JSON event log at `/var/log/suricata/eve.json`.
7. Restarted the Wazuh agent after changing its log-collection configuration.

## Detection and log flow

```text
Nmap activity / lab network traffic
                 |
                 v
       Kali Linux network interface
                 |
                 v
             Suricata
        (rules inspect traffic)
                 |
                 v
       EVE JSON event log
 /var/log/suricata/eve.json
                 |
                 v
           Wazuh agent
                 |
                 v
       Wazuh manager / dashboard
```

## What this practical demonstrates

- Deploying a network monitoring tool on a Linux agent.
- Configuring the monitored network range and interface.
- Using Nmap-generated traffic as input for a network monitoring exercise.
- Understanding how IDS rules are used to inspect network activity.
- Configuring JSON log collection through a Wazuh agent.
- Understanding the difference between a Suricata event, a collected log and a Wazuh-generated alert.

## Important distinction

Suricata can write events to its EVE JSON log. The Wazuh agent can be configured to collect that file. These steps alone do not prove that every event reached the Wazuh dashboard or that Wazuh generated a corresponding alert. Those outcomes should only be claimed when the actual dashboard or alert evidence confirms them.

## Configuration and security note

The lab configuration included a rule-file permission command using `chmod 777`. This is recorded as part of the exercise, not recommended for production. Production systems should use restrictive ownership and permissions appropriate to the Suricata service.

## Evidence and analysis

The original terminal captures from the practical should be stored here and referenced below once they are available in this repository. The exact Nmap command, target IP, Suricata alert text, timestamps and event fields must be transcribed from those original captures rather than guessed.

Planned evidence filenames (use the original screenshots, not recreated examples):

- `evidence/01-suricata-kali-configuration.png`
- `evidence/02-nmap-lab-activity.png`
- `evidence/03-suricata-alert-or-event-output.png`

## Learning outcome

This practical helped me connect network reconnaissance activity with IDS monitoring and centralized log collection. It provided experience with the relationship between Nmap, Suricata, EVE JSON logs and the Wazuh agent in a small virtual lab.
