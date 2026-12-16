# Custom Wazuh Detection Rules

This directory documents the custom Wazuh rules created and tested in the home lab.

Custom rules are stored in:

```text
/var/ossec/etc/rules/local_rules.xml
```

Keeping custom rules in `local_rules.xml` avoids directly editing Wazuh's vendor-supplied ruleset files.

## Rule summary

| Rule ID | Event ID | Event source/activity | Level | Purpose |
|---|---:|---|---:|---|
| 100500 | 4103 | PowerShell Module Logging | 5 | Detect PowerShell module logging activity. |
| 100501 | 140 | Microsoft-Windows-TaskScheduler/Operational | 3 | Detect a scheduled task being updated. |
| 100502 | 129 | Microsoft-Windows-TaskScheduler/Operational | 3 | Detect a scheduled task launching a process. |

## Rule 100500 — PowerShell Module Logging

- **Event ID:** 4103
- **Description:** Windows PowerShell module logging activity.
- **Level:** 5
- **Parent rule:** 60009

The rule matches Windows Event ID 4103 under the parent rule 60009. During troubleshooting, the parent rule was corrected so the custom rule could match the intended event.

The rule was validated by generating controlled PowerShell activity and confirming an alert with rule ID 100500 in Wazuh.

## Rule 100501 — Task Scheduler task updated

- **Event ID:** 140
- **Provider:** `Microsoft-Windows-TaskScheduler`
- **Channel:** `Microsoft-Windows-TaskScheduler/Operational`
- **Level:** 3
- **MITRE ATT&CK technique referenced:** T1053.005 — Scheduled Task/Job: Scheduled Task

This rule was used to identify task-update activity. Routine Windows maintenance and update activity was observed during testing. The rule level was lowered from 5 to 3 to reduce low-value alert noise.

A level 3 alert is still useful for visibility, but it should be triaged using event details and surrounding activity.

## Rule 100502 — Task Scheduler launched process

- **Event ID:** 129
- **Provider:** `Microsoft-Windows-TaskScheduler`
- **Channel:** `Microsoft-Windows-TaskScheduler/Operational`
- **Level:** 3
- **MITRE ATT&CK technique referenced:** T1053.005 — Scheduled Task/Job: Scheduled Task

This rule was used to identify Task Scheduler process-launch activity. Test observations included Windows Error Reporting (`wermgr.exe`) and Microsoft Edge Update activity. Those examples appeared consistent with ordinary system or application activity based on the names observed, but an alert alone is not enough to establish whether activity is benign or malicious.

## Rule levels

Wazuh rule levels communicate alert severity/priority. They do not independently establish that an event is malicious.

The levels documented here are the configured levels observed for these custom rules during the lab work. Rule levels can be adjusted as detections are tuned, so verify the current configuration before relying on this documentation as a live configuration reference.

## Validation workflow

The manager configuration was checked with:

```bash
sudo /var/ossec/bin/wazuh-analysisd -t
```

After a valid configuration, the manager was restarted when required:

```bash
sudo systemctl restart wazuh-manager
```

The service status can be checked with:

```bash
sudo systemctl status wazuh-manager
```

To validate a detection, generate or identify the relevant event, then confirm its event ID, rule ID, timestamp, and endpoint in the Wazuh Dashboard or alert data.

## Evidence

- [PowerShell rule 100500 — Event ID 4103](../screenshots/powershell/100500-4103.png)
- [Task Scheduler rule 100501](../screenshots/task-scheduler/100501.png)
- [Task Scheduler rule 100502](../screenshots/task-scheduler/100502.png)

## Analyst reminder

Treat alerts as investigation leads. Review the event provider, event ID, timestamp, account, task name, process path, and surrounding events before deciding whether activity is expected or suspicious.
