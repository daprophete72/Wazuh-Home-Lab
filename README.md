# Wazuh Home Lab: Windows Endpoint Monitoring & Detection

A cybersecurity home lab built with Wazuh, Ubuntu Server, and a Windows 10 endpoint. The project focuses on endpoint telemetry collection, endpoint detection, custom detection rules, and investigation of Windows security events.

This lab demonstrates how endpoint activity is collected by the Wazuh agent, analyzed by the Wazuh Manager, and presented through the Wazuh Dashboard for security monitoring and investigation.

## Goals
- Deploy Wazuh in a virtualized Ubuntu Server environment.
- Enroll a Windows endpoint using the Wazuh agent.
- Collect Windows security and operational events.
- Configure File Integrity Monitoring (FIM).
- Build, validate, and test custom detection rules.
- Investigate alerts and document evidence-based findings.

## Lab architecture

```text
Windows 10 endpoint
  └─ Wazuh agent collects configured event data
       │ VirtualBox port forwarding
       ▼
Ubuntu Server VM
  ├─ Wazuh Manager: receives events and evaluates rules
  ├─ Wazuh Indexer: stores and indexes searchable data
  └─ Wazuh Dashboard: investigation interface
       ▼
Analyst reviews events, alerts, and findings
```

The Wazuh agent is the endpoint data collector. Windows does not forward events directly to Ubuntu independently of the agent.

## Technologies
- Wazuh 4.14.11
- Ubuntu Server 24.04 LTS
- Windows 10
- Oracle VirtualBox
- PowerShell, XML, JSON, Windows Event Logs

## Work completed

### Platform and endpoint
- Installed Wazuh components on an Ubuntu Server virtual machine.
- Enrolled a Windows endpoint and verified agent connectivity.

### Monitoring
- **File Integrity Monitoring:** tested file creation, modification, and deletion.
- **Authentication:** reviewed successful logon (4624) and failed logon (4625) events.
- **Process monitoring:** reviewed process creation events (4688).
- **PowerShell:** investigated Module Logging (4103) and Script Block Logging (4104).
- **Task Scheduler:** reviewed task updates and process-launch activity.

### Custom detection rules

| Rule ID | Detection | Level | Validation notes |
|---|---|---:|---|
| 100500 | PowerShell Module Logging, Event ID 4103 | 5 | Controlled event traced into Wazuh archives and matched an alert. |
| 100501 | Task Scheduler task updated, Event ID 140 | 3 | Routine task activity reviewed; level lowered to reduce low-value alert noise. |
| 100502 | Task Scheduler launched a process, Event ID 129 | 3 | Task/process examples observed and reviewed. |

Wazuh rule levels indicate alert priority; they do not prove that an event is malicious.

## Screenshot evidence

The screenshots below show selected evidence from the lab. Additional screenshots and event details are organized in the `screenshots/` directory.

### Lab overview

![Wazuh dashboard](screenshots/overview/Dashboard.png)

![Windows endpoint overview](screenshots/overview/endpoint.png)

### PowerShell monitoring

**Event ID 4103 — custom rule 100500**

![PowerShell Event ID 4103](screenshots/powershell/100500-4103.png)

**Event ID 4104 — built-in rule 91816**

![PowerShell Event ID 4104](screenshots/powershell/91816-4104.png)

### Task Scheduler monitoring

**Custom rule 100501 — task updated (Event ID 140)**

![Task Scheduler rule 100501](screenshots/task-scheduler/100501.png)

**Custom rule 100502 — task launched process (Event ID 129)**

![Task Scheduler rule 100502](screenshots/task-scheduler/100502.png)

### Windows authentication monitoring

**Event ID 4625 — failed logon**

![Windows failed logon event](screenshots/authentication/4625.png)

### File Integrity Monitoring

![File Integrity Monitoring test](screenshots/FIM/FIM%20Test.png)

## Example investigations
- [PowerShell Event ID 4103](investigations/powershell-4103.md)
- [Windows authentication events](investigations/windows-authentication.md)
- [File Integrity Monitoring (FIM)](investigations/file-integrity-monitoring.md)
- [Lab architecture and data flow](docs/architecture.md)
- [Custom detection rules](rules/README.md)

## Lessons learned
- **Archives** show collected events; **alerts** show events that matched alert-generating rules.
- An alert is a lead for investigation, not proof of compromise.
- Context matters: inspect the provider, channel, timestamp, account, logon type, task name, process path, and related events.
- Keep custom rules in `/var/ossec/etc/rules/local_rules.xml`; avoid modifying vendor rule files directly.
- Validate rule configuration before restarting the manager.

## Troubleshooting experience
A custom PowerShell rule initially failed to match the intended event. The parent rule was corrected, the configuration validated, and a controlled Event ID 4103 subsequently matched custom rule 100500.

The vulnerability-scanner feed also experienced a database checksum error. The scanner later restarted and the update process completed. This is documented as a recovery observed at that time, not a guarantee the issue cannot recur.

## Repository structure
- `docs/` — architecture and project notes.
- `investigations/` — example alert investigations.
- `rules/` — custom detection rule documentation.
- `screenshots/` — visual evidence grouped by monitoring category.

## Future Development
This is my first hands-on SIEM home lab project, and I'm using it as a foundation so I can continue to develop my skills. I plan to build additional projects, explore more detection and threat-hunting techniques, and expand my experience with security tools and technologies.

## Security and privacy
This is a learning lab, not a production SOC deployment. Do not commit passwords, API keys, tokens, raw endpoint logs, virtual machine disks, backups, or unreviewed configuration files. Sanitize screenshots, logs, and configuration examples before publishing.

## Project status
Core lab deployment, Windows endpoint connectivity, endpoint monitoring tests, and custom detection rule validation are complete. Documentation, screenshot organization, and SOC investigation practice are ongoing. Vulnerability-feed health will continue to be monitored as part of ongoing lab maintenance.

## Author
Dylan Prophete
