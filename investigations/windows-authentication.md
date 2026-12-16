# Windows Authentication Event Investigation

## Objective

Review Windows authentication events collected by the Wazuh agent and understand the difference between successful and failed logons.

## Event IDs reviewed

| Event ID | Meaning |
|---|---|
| 4624 | A logon was successful. |
| 4625 | A logon attempt failed. |

These events provide evidence about authentication activity. They must be interpreted with their surrounding context.

## Test performed

A controlled failed sign-in test was performed by locking the Windows session and attempting to unlock it with an incorrect password.

The resulting Windows Security event was identified as:
- Event ID: `4625`
- Event Record ID: `860922`
- Logon Type: `7` — unlock
- Source address shown in the event: `127.0.0.1`

The event was found in the Wazuh archives using:

```bash
sudo grep -a '"eventRecordID":"860922"' /var/ossec/logs/archives/archives.json
```

## Wazuh alert review

The failed logon was matched by Wazuh rule `60122`, described as **Logon Failure - Unknown user or bad password**, with level 5.

The event context showed a local session-unlock attempt. Because this was the deliberate incorrect-password test, it should not be interpreted as evidence of an external attack.

Successful logon events (4624) were also observed in the Wazuh Dashboard, including local logon activity.

## Interpretation

When investigating authentication alerts, review:
- Event ID and event description.
- Timestamp.
- Account involved.
- Logon type.
- Source address, when present.
- Whether the activity was expected or part of a controlled test.
- Related successful or failed logons around the same time.

A failed logon is not automatically malicious. Repeated failures, unfamiliar accounts, unexpected source systems, or unusual timing may warrant further investigation.

## Result

**Successful.** Windows Security events 4624 and 4625 were visible in Wazuh. A controlled failed unlock attempt was traced into Wazuh archives and reviewed as a local test event.

## Evidence

Screenshots are stored in the repository:
- [Event ID 4625](../screenshots/authentication/4625.png)
- [Additional Event ID 4625 evidence](../screenshots/authentication/Event%20ID%204625%20cont.png)
- [Additional Event ID 4625 evidence](../screenshots/authentication/Event%20ID%204625%20cont%202.png)

## Key takeaway

This investigation demonstrates how Windows authentication events can be collected and reviewed in Wazuh. Event context is essential: the controlled failed unlock in this test was local activity, not proof of an attack.
