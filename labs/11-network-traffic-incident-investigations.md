# Lab 11: Network Traffic & Incident Investigations

**Tools:** Wireshark · **Platforms:** TryHackMe, Blue Team Labs Online (BTLO), Per Scholas labs · **Focus:** SOC investigation

## Scenario
Use packet captures and alerts to figure out what happened on a network: what infected a host, what it talked to afterward, and whether ransomware was involved.

## What I did
**TryHackMe: Carnage**
- Analyzed a packet capture from an infected host in Wireshark and followed its traffic from the initial suspicious download through the follow-on malicious communication.
- Pulled out indicators of compromise (domains, IP addresses, files) that a SOC would block and hunt for.

**BTLO: Network Analysis (Ransomware)**
- Investigated a packet capture to identify ransomware activity on the network.

**TryHackMe SOC Level 1 and Wireshark rooms**
- Completed alert triage and SOC fundamentals rooms, plus Wireshark Basics, Wireshark 101 and Wireshark Traffic Analysis.

**Per Scholas labs**
- Incident response detection, digital forensics, and detecting and responding to malware.

## Security takeaways
- Packet captures show what really happened on the wire, even when endpoint logs are missing or deleted.
- Good triage means turning traffic into indicators of compromise and a clear timeline other analysts can act on.
- Filtering in Wireshark (by protocol, host and conversation) is the fastest way to get from thousands of packets to the few that matter.
