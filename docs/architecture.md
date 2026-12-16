# Wazuh Home Lab Architecture and Data Flow

## Overview

This home lab uses a Windows 10 endpoint monitored by a Wazuh agent. The Wazuh Manager and supporting components run on an Ubuntu Server virtual machine hosted in Oracle VirtualBox.

The purpose of the setup is to collect endpoint telemetry, analyze Windows events, generate alerts when configured rules match, and review the results in the Wazuh Dashboard.

## Components

| Component | Role |
|---|---|
| Windows 10 | Endpoint being monitored. |
| Wazuh agent | Collects configured endpoint events and sends them to the manager. |
| Oracle VirtualBox | Runs the Ubuntu Server virtual machine and provides the virtual network/port-forwarding configuration. |
| Ubuntu Server | Guest operating system hosting the Wazuh server components. |
| Wazuh Manager | Receives agent data, decodes events, and evaluates rules. |
| Wazuh Indexer | Stores and indexes data for searching. |
| Wazuh Dashboard | Web interface used to review alerts and investigate endpoint activity. |

## Data flow

```text
Windows 10 endpoint
      |
      | Windows event logs and monitored activity
      v
Wazuh agent on Windows
      |
      | Agent communication through VirtualBox port forwarding
      v
Wazuh Manager on Ubuntu Server
      |
      | Decode events and evaluate rules
      v
Wazuh Indexer
      |
      | Searchable event and alert data
      v
Wazuh Dashboard
      |
      v
Analyst reviews and investigates
```

The Wazuh agent is the component that collects and sends configured endpoint data. Windows itself is not independently forwarding these events to Ubuntu.

## VirtualBox networking

The Ubuntu Server VM runs inside VirtualBox on the Windows host. Port forwarding was configured so the Windows agent can communicate with the Wazuh Manager through the host.

The lab used these forwarding mappings:

| Host port | Guest port | Purpose |
|---:|---:|---|
| 1514 | 1514 | Wazuh agent communication |
| 1515 | 1515 | Agent enrollment/registration |

The Windows agent was configured to connect to `127.0.0.1` on the host side of the forwarding configuration. VirtualBox forwards that traffic to the corresponding port on the Ubuntu guest.

Port forwarding does not mean Windows event logs are sent directly by VirtualBox. The Wazuh agent collects the configured events and uses the network connection to send agent data to the manager.

## Event processing

1. A user or system action occurs on Windows, such as a PowerShell command, a logon attempt, or a file change in a monitored directory.
2. The relevant Windows event channel or monitored path records the activity.
3. The Wazuh agent collects the configured event or file-integrity information.
4. The agent sends the data to the Wazuh Manager.
5. The manager decodes the event and evaluates applicable rules.
6. Events that match alert-generating rules are written as alerts and indexed.
7. The analyst searches and reviews the information in the Wazuh Dashboard.

## Main monitoring examples

- PowerShell Module Logging: Event ID 4103, matched by custom rule 100500 in the lab.
- PowerShell Script Block Logging: Event ID 4104, observed with built-in rule 91816.
- Windows authentication: Event IDs 4624 (successful logon) and 4625 (failed logon).
- Task Scheduler: Event IDs 140 and 129, matched by custom rules 100501 and 100502.
- File Integrity Monitoring: monitored test directories for file creation, modification, and deletion.

## Important distinction: archives and alerts

- **Archives** contain collected event data, including events that may not trigger an alert.
- **Alerts** contain events that matched rules configured to generate alerts.

An event appearing in archives does not necessarily mean it will appear in alerts.

## Security and scope

This is a personal learning environment using a Windows 10 endpoint and an Ubuntu Server virtual machine. It is not a production deployment. File Integrity Monitoring only covers the directories configured for monitoring; it does not automatically monitor every file on the endpoint.

Do not publish credentials, private keys, raw logs containing personal information, or unredacted configuration files.
