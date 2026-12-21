# Wazuh Alert Ticketing with Jira Service Management

## What I documented

The original lab screenshots record a Wazuh-to-Jira integration named `custom-jira`, using JSON alert format and a configured threshold of level 3. A test issue `OPS-1` was shown in Jira. The screenshots also showed Wazuh alert tickets, including a Sysmon process-creation alert.

## Security handling

The public example script in the original monitoring repository was reconstructed from a screenshot. It is not a byte-for-byte copy of the original lab script and has not been tested in this pass. I do not claim that this reconstructed script works.

The original screenshots containing an API-token dialog, private Jira tenant details or account information are not copied into this repository. Credentials must be supplied outside source control.

## SOC L1 relevance

A ticketing integration can help route qualifying alerts into a queue for triage, assignment and tracking. The analyst still needs to validate the alert, add investigation context and follow the incident-handling process.

## Evidence limitations

The historical screenshot of issue `OPS-1` supports that a test issue was displayed during the original lab. It does not validate the reconstructed Python script now stored in the other repository. The script needs a safe local test with mocked HTTP responses before any claim about its current behaviour.
