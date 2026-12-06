# Lab 9: Network Edge Telemetry & Rogue Device Detection (Splunk)

**Tools:** Splunk Enterprise, Cisco switch syslog · **Focus:** Network monitoring and threat detection

## Scenario
Get visibility into what is happening at the network edge (who changed a switch config, which ports are flapping, and whether an unknown device just plugged in) and alert on it in real time.

## What I did
**Ingest**
- Sent Cisco switch syslog into Splunk so every configuration change, interface state change and port-security event became searchable.

**Network operations dashboard**
- **Configuration Audit Trail:** a table of every "configured from console" event with time and source host, so any change to the switch can be traced.
- **Unstable Interfaces:** a chart of interfaces going up and down (VLAN flapping showed up here).
- **Port Security Violations:** violations counted by port, so you can see exactly which port an unauthorized device was plugged into.

**Real-time alert**
- Built a real-time alert, **CRITICAL: Rogue Device Detected**, that triggers on port-security violations and writes each trigger to Triggered Alerts.
- Confirmed it works: the trigger history shows the alert firing on port-security violations.

## Security takeaways
- Network devices are log sources too. Switch syslog shows rogue devices and unauthorized changes that endpoint logs never see.
- A config audit trail answers "who changed what, and when" during an incident.
- Port security plus a real-time alert turns a physical intrusion (someone plugging into a wall jack) into an alert an analyst sees within seconds.
