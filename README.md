# Cybersecurity Labs: SOC Operations, Network Security, Access Control & Risk

Hands-on labs I completed during the **Per Scholas Cybersecurity program (Atlanta, 2026)** and on TryHackMe and Blue Team Labs Online, written up in my own words: what I configured or investigated, the tools I used, and the security lesson from each one.

> Labs 1–8 were built in Cisco Packet Tracer and a Linux Security Workstation VM; those scenarios are from the Cisco Networking Academy curriculum. Labs 9–12 cover Splunk, Active Directory, Wireshark and Windows endpoint work. The write-ups and findings are mine.

## Lab index

| # | Lab | Focus | Key skills |
|---|---|---|---|
| 1 | [Wireless router hardening](labs/01-wireless-router-hardening.md) | Network hardening | Default credentials, remote mgmt, WPA2/AES, guest isolation |
| 2 | [Telnet vs. SSH remote access](labs/02-telnet-vs-ssh.md) | Secure protocols | SSH, insecure protocol identification |
| 3 | [AAA, email & FTP access control](labs/03-aaa-access-control.md) | Identity & access | RADIUS/AAA, WPA2-Enterprise, least privilege |
| 4 | [IoT physical security](labs/04-iot-physical-security.md) | IoT / physical security | Device registration, sensors, alarms |
| 5 | [Password cracking with fcrackzip](labs/05-password-cracking-fcrackzip.md) | Cryptography | Brute force, password length vs. time |
| 6 | [Enterprise risk assessment](labs/06-enterprise-risk-assessment.md) | Risk & governance | Asset inventory, threats, mitigations |
| 7 | [OWASP Top 10 investigation](labs/07-owasp-top-10.md) | Application security | Broken access control, injection, misconfiguration |
| 8 | [Networking fundamentals for analysts](labs/08-networking-fundamentals.md) | Networking | NAT, DHCP, MAC vs. IP, routing, ping |
| 9 | [Network edge telemetry & rogue device detection](labs/09-network-edge-telemetry-splunk.md) | SIEM / network monitoring | Splunk, Cisco syslog, dashboards, real-time alerting |
| 10 | [Active Directory compromise recovery](labs/10-active-directory-compromise-recovery.md) | Incident response | AD containment, attack pattern, root cause, hardening |
| 11 | [Network traffic & incident investigations](labs/11-network-traffic-incident-investigations.md) | SOC investigation | Wireshark, IOCs, ransomware analysis, alert triage |
| 12 | [Windows endpoint hardening & administration](labs/12-windows-endpoint-hardening.md) | Endpoint security / IT admin | BitLocker, Group Policy, firewall, least privilege |

## Why these matter for SOC, IT operations and IT support roles
- **Detection and investigation** (labs 9–11) are the daily work of a SOC: get the right logs into the SIEM, alert on what matters, and turn traffic and alerts into a clear timeline.
- **Hardening and access control** (labs 1, 3, 12) are what analysts check first when an alert fires: was the drive encrypted, was the default password changed, did the user have more rights than they needed?
- **Networking fundamentals** (NAT, DHCP, MAC/IP, routing) are how you read logs and packet captures and trace where traffic really came from.
- **Risk assessment and OWASP** connect technical findings to business impact, which is how incidents get prioritized.

## Related project
[Threat Hunting with Splunk: Brute-Force Detection Lab](https://github.com/FHewitt25/splunk-bruteforce-detection-lab): detecting credential attacks in a segmented home SOC lab.

---
**Fabian Hewitt** · CompTIA Security+ · Splunk Core Certified Power User · [LinkedIn](https://www.linkedin.com/in/fabian-hewitt-792712250)
