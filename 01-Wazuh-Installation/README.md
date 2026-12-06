# Wazuh Installation and Endpoint Monitoring

## Project Overview

This project documents the setup of a small security-monitoring home lab using Wazuh. The objective was to understand how a SIEM platform can collect endpoint information centrally and provide visibility into connected systems.

## Lab Environment

| Component | Details |
|---|---|
| SIEM platform | Wazuh |
| Server | Ubuntu Linux virtual machine |
| Endpoints | Windows 11 and Kali Linux virtual machines |
| Endpoint software | Wazuh Agent |
| Virtualization | Oracle VirtualBox |
| Configuration tools | PowerShell and Linux terminal |

## Work Completed

1. Installed the Wazuh server and accessed its dashboard from the Ubuntu environment.
2. Installed and configured a Wazuh agent on the Windows 11 endpoint.
3. Installed and configured a Wazuh agent on the Kali Linux endpoint.
4. Connected both agents to the Wazuh server.
5. Checked the agent connection status in the Wazuh dashboard.

## Verification Evidence

The screenshot below records the Wazuh dashboard's agent-status view and is included as evidence of the endpoint connection check.

![Wazuh agents status](screenshots/01-wazuh-agents-status.png)

## What I Learned

- The role of a SIEM platform in centralized security monitoring.
- How endpoint agents communicate with a central Wazuh server.
- Why endpoint visibility and log collection matter in a SOC.
- How to check whether monitored endpoints are connected through the dashboard.

## Tools Used

Wazuh, Ubuntu Linux, Windows 11, Kali Linux, Oracle VirtualBox, PowerShell and Linux terminal.

## Scope and Limitations

This write-up documents the installation, agent setup and connectivity check completed in this lab. It does not claim that I created custom detection rules, generated a particular security alert, or completed incident-response validation as part of this exercise. Those activities will be documented separately when supported by lab evidence.

## Conclusion

This exercise gave me practical exposure to deploying Wazuh and connecting Windows and Linux endpoints for centralized monitoring. It forms the foundation for my further SOC lab work.
