# Network Security Monitoring & Intrusion Detection with Snort

A network security lab using Snort on Ubuntu and pfSense to monitor network traffic, detect suspicious activity, and review security alerts.

## Lab Architecture

- **Ubuntu:** monitored server and Snort sensor.
- **pfSense:** firewall/router running Snort.
- **Kali Linux:** isolated security testing machine.

<img width="1116" height="555" alt="Network topology" src="https://github.com/user-attachments/assets/345fa53e-6f05-46f6-b4ca-d76ba48531e8" />

## Security Monitoring

- Configured Snort Community and Emerging Threats rules with rule updates every 12 hours.
- Enabled LAN1 monitoring and forwarded security alerts to the system log.
- Reviewed source and destination IPs, ports, protocols, priorities, and rule descriptions to assess suspicious traffic.

<img width="1152" height="507" alt="Snort monitoring configuration" src="https://github.com/user-attachments/assets/eef6f521-598f-4430-b2d7-55674ed4451d" />

## Threat Detection & Alert Analysis

| Scenario | Detection approach |
|---|---|
| SYN Flood | TCP SYN traffic threshold and alert review. |
| SQL Injection | Signature-based detection of suspicious SQL patterns. |
| Nmap Port Scan | Review of reconnaissance and port scanning alerts. |

Custom SYN Flood and SQL Injection rules: [rules/local.rules](rules/local.rules).

### SYN Flood

<img width="747" height="242" alt="Alert log during the SYN Flood test scenario" src="https://github.com/user-attachments/assets/423f2784-9386-4345-9f5d-a7423cc5b872" />

### SQL Injection

<img width="867" height="148" alt="SQL Injection alert log" src="https://github.com/user-attachments/assets/5f880bb8-05f0-4e22-b88d-2fd09970c3d2" />

### Port Scan

<img width="878" height="200" alt="Port Scan alert log" src="https://github.com/user-attachments/assets/6dda7ab1-3926-4144-97cc-cb10caa98c99" />

## Scope

The lab operated in detection and alerting mode with automatic blocking disabled. An alert is an indication for investigation, not confirmation of successful exploitation.

Reference: *Group 02 — Project Report: Snort* (UIT, NT132.O21, 2024). Recreated figures are illustrative.

AI Assistance: AI tools were used to organize repository documentation, making evidence clearer and visualize the lab architecture based on the referenced Snort lab.
