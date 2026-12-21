# File Integrity Monitoring with Wazuh

## What I documented

I used Wazuh Syscheck to monitor file changes on the Kali Linux agent and reviewed the resulting events in the Wazuh dashboard.

## Observed evidence

The Wazuh view was filtered with `rule.groups:syscheck` and `agent.id:002`. The agent was displayed as `Linux1`. Visible events included file additions for `demo5.txt`, `demo2.txt` and `malware2.sh`, plus temporary-file add/delete activity. The filename `malware2.sh` alone does not prove that the file was malicious.

The screenshot of the configuration is retained in the original monitoring repository. It is not copied here because the screenshot has not been independently re-inspected for private details in this pass.

## SOC L1 relevance

I would validate the changed path, operation, endpoint and timestamp; check whether the change was approved; and correlate it with user and process activity. A file-change alert detects a change, not its cause or maliciousness.

## Evidence limitations

The exact full Syscheck configuration and a reproducible benign-change test record are not included here. I do not claim that every monitored path or real-time setting was validated.
