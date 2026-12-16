# File Integrity Monitoring (FIM) Investigation

## Objective

Verify that Wazuh File Integrity Monitoring (FIM) detects file changes in configured directories on the Windows endpoint, including file creation, modification, and deletion.

## Environment

- **Endpoint:** Windows 10
- **Wazuh agent:** `Windows-PC` (agent ID `001`)
- **Wazuh Manager:** Running on an Ubuntu Server virtual machine
- **Feature:** Wazuh File Integrity Monitoring (Syscheck)
- **Test directory:** `C:\\Users\\dapge\\Desktop\\Wazuh-FIM-Demo`

## Configuration

The Windows agent was configured to monitor the test directory in real time:

```xml
<directories check_all="yes" realtime="yes">C:\\Users\\dapge\\Desktop\\Wazuh-FIM-Demo</directories>
```

A second test directory was also configured:

```xml
<directories check_all="yes" realtime="yes">C:\\Users\\dapge\\Wazuh-FIM-Test</directories>
```

The `check_all="yes"` option enables checks across the configured file attributes, while `realtime="yes"` enables real-time monitoring for changes in the directory.

After updating the Windows agent configuration, the Wazuh agent service was restarted.

## Test performed

A test file named `test-file.txt` was used in the `Wazuh-FIM-Demo` directory. Three file operations were performed:

1. Created the test file.
2. Modified the test file.
3. Deleted the test file.

The resulting alerts were reviewed in the Wazuh Dashboard.

## Results

All three file operations generated Wazuh alerts:

| File operation | Wazuh rule ID | Rule level | Timestamp |
|---|---:|---:|---|
| File added | 554 | 5 | Dec. 15, 2026 — 12:50:29.756 |
| File modified | 550 | 7 | Dec. 15, 2026 — 12:52:52.758 |
| File deleted | 553 | 7 | Dec. 15, 2026 — 12:54:11.263 |

The alerts corresponded to the controlled test actions. This confirmed that Wazuh detected file creation, modification, and deletion in the monitored directory.

## Interpretation

File Integrity Monitoring helps identify changes to files and directories that have been configured for monitoring. These changes can be useful during security investigations because unexpected file modifications may indicate suspicious activity.

However, a FIM alert does not automatically mean a file change is malicious. An analyst should review:

- The file path and filename.
- The type of change (added, modified, or deleted).
- The event timestamp.
- The user or process responsible, when that information is available.
- Whether the change was expected or authorized.
- Related alerts and endpoint activity around the same time.

**Scope limitation:** This lab monitored only the directories explicitly configured in the Windows agent. It did not monitor the entire Windows system.

## Result

**Successful.** Wazuh generated alerts for the controlled creation, modification, and deletion of `test-file.txt` in the configured FIM test directory.

## Evidence

The combined FIM test screenshot is available here:

- [FIM test — file added, modified, and deleted](../screenshots/FIM/FIM%20Test.png)

## Key takeaway

This investigation demonstrates how to configure real-time File Integrity Monitoring for selected Windows directories, perform controlled file-change tests, and verify the resulting alerts in the Wazuh Dashboard. It also demonstrates why analysts must distinguish expected file activity from changes that require further investigation.
