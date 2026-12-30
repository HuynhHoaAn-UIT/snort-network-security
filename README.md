# Network Intrusion Detection & Prevention with Snort

A network security lab using Snort IDS/IPS on Ubuntu and pfSense to monitor traffic, detect suspicious activity, and review security alerts.

## Lab Architecture

- **Ubuntu:** monitored server and Snort sensor.
- **pfSense:** router/firewall running the Snort package.
- **Kali Linux:** isolated security testing machine.

> **Image to add — Report page 7:** lower diagram under Advanced configuration (network topology). Save as `images/topology.png`.

<!-- ![Network topology](images/topology.png) -->

## Security Monitoring

Snort analyzes network traffic against detection rules and generates alerts for suspicious patterns.

- Enable the Snort Community and Emerging Threats rules; configure rule updates every 12 hours.
- Enable monitoring on LAN1 and send alerts to the system log.
- Review alerts in the Snort console and pfSense interface.

Custom detection rules from the report are in [rules/local.rules](rules/local.rules). The lab disabled automatic blocking during testing.

> **Image to add — Report page 20:** upper screenshot showing the Snort interface started successfully. Save as `images/snort-interface.png`.

<!-- ![Snort interface](images/snort-interface.png) -->

## Detection Results

| Scenario | Detection and alert review |
|---|---|
| SYN Flood | Detected abnormal TCP SYN traffic using a custom threshold rule. |
| SQL Injection | Detected a suspicious SQL pattern using a custom signature rule. |
| Nmap Port Scan | Detected scanning activity and reviewed the resulting alerts. |

### SYN Flood

> **Image to add — Report page 24:** lower screenshot captioned “SYN attack detected in the Alert Log”. Save as `images/syn-flood-alert.png`.

<!-- ![SYN Flood alert](images/syn-flood-alert.png) -->

### SQL Injection

> **Image to add — Report page 27:** third screenshot, captioned “SQL Injection detected by Snort in the Alert Log”. Save as `images/sql-injection-alert.png`.

<!-- ![SQL Injection alert](images/sql-injection-alert.png) -->

### Port Scan

> **Image to add — Report page 29:** final screenshot, captioned “N-map attack detected in the Snort Alert Log”. Save as `images/port-scan-alert.png`.

<!-- ![Port Scan alert](images/port-scan-alert.png) -->

## Reference

Based on *Group 02 — Project Report: Snort* (UIT, NT132.O21, 2024). This repo documents the reported lab; it does not include live cloud integration or a standalone deployment. The custom rules are transcribed from pages 22 and 26 and require a compatible Snort configuration. Testing must be restricted to an authorized lab.
