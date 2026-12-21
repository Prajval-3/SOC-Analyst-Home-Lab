# Windows 11 CIS Assessment in Wazuh

## What I reviewed

I reviewed the Wazuh Security Configuration Assessment results for the CIS Microsoft Windows 11 Enterprise Benchmark v3.0.0.

The screenshot records a scan on 3 December 2026 at 12:43:57 and shows:

| Result | Count |
|---|---:|
| Passed | 123 |
| Failed | 349 |
| Not applicable | 10 |
| Total checks | 482 |
| Displayed score | 26% |

## Failed checks visible in the screenshot

- **26000 — Enforce password history:** failed; the benchmark expects 24 or more remembered passwords.
- **26002 — Minimum password age:** failed; the benchmark expects at least one day.
- **26003 — Minimum password length:** failed; the benchmark expects 14 or more characters.

The screenshot does not show the exact current policy values, so I do not state them.

## Screenshot evidence

![Wazuh Windows CIS assessment results](evidence/cis-assessment-results.png)

## SOC L1 relevance

A failed benchmark check is a configuration-compliance finding, not proof of compromise. I would confirm the current policy, check whether it is controlled by domain policy, route approved remediation to the system administrator and verify the result with another assessment.

## Evidence limitations

The original dashboard screenshot remains in the monitoring repository. It is not copied here until it has been re-inspected for private information. These figures describe that one scan and may change.
