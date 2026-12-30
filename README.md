# Network Intrusion Detection & Prevention with Snort

A network security lab using Snort IDS/IPS on Ubuntu and pfSense to monitor traffic, detect suspicious activity, and review security alerts.

## Lab Architecture

- **Ubuntu:** monitored server and Snort sensor.
- **pfSense:** router/firewall running the Snort package.
- **Kali Linux:** isolated security testing machine.

<img width="1116" height="555" alt="image" src="https://github.com/user-attachments/assets/345fa53e-6f05-46f6-b4ca-d76ba48531e8" />



## Security Monitoring

Snort analyzes network traffic against detection rules and generates alerts for suspicious patterns.

- Enable the Snort Community and Emerging Threats rules; configure rule updates every 12 hours.
- Enable monitoring on LAN1 and send alerts to the system log.
- Review alerts in the Snort console and pfSense interface.

Custom detection rules from the report are in [rules/local.rules](rules/local.rules). The lab disabled automatic blocking during testing.
<img width="1152" height="507" alt="image" src="https://github.com/user-attachments/assets/eef6f521-598f-4430-b2d7-55674ed4451d" />


<!-- ![Snort interface](images/snort-interface.png) -->

## Detection Results

| Scenario | Detection and alert review |
|---|---|
| SYN Flood | Detected abnormal TCP SYN traffic using a custom threshold rule. |
| SQL Injection | Detected a suspicious SQL pattern using a custom signature rule. |
| Nmap Port Scan | Detected scanning activity and reviewed the resulting alerts. |

### SYN Flood
<img width="747" height="242" alt="image" src="https://github.com/user-attachments/assets/423f2784-9386-4345-9f5d-a7423cc5b872" />

### SQL Injection

<img width="867" height="148" alt="image" src="https://github.com/user-attachments/assets/5f880bb8-05f0-4e22-b88d-2fd09970c3d2" />



### Port Scan

<img width="878" height="200" alt="image" src="https://github.com/user-attachments/assets/6dda7ab1-3926-4144-97cc-cb10caa98c99" />



