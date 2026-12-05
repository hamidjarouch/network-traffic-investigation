# Port Scan Investigation

## Incident Summary

- Incident Type: Network Port Scanning
- Severity: Low (Laboratory Simulation)
- Status: Investigated
- Environment: Kali Linux / VirtualBox
- Detection Tool: Wireshark
- Simulation Tool: Nmap

## Investigation Objective

Identify network reconnaissance activity by analyzing
TCP connection attempts across multiple destination ports.

## Detection Method

Network traffic was captured using Wireshark during
an authorized local Nmap scan.

The following display filter identifies initial
TCP SYN packets:

`tcp.flags.syn == 1 && tcp.flags.ack == 0`

TCP reset responses can be identified using:

`tcp.flags.reset == 1`

## Investigation Findings

- Repeated TCP connection attempts.
- Multiple destination ports targeted.
- TCP SYN and RST packet activity.
- Traffic associated with a controlled local scan.

## MITRE ATT&CK Mapping

- Tactic: Discovery
- Technique: T1046
- Name: Network Service Discovery

Reference:
https://attack.mitre.org/techniques/T1046/

## Recommended Response

1. Identify the source IP address.
2. Determine the targeted destination ports.
3. Validate whether scanning is authorized.
4. Correlate activity with firewall and SIEM logs.
5. Escalate unauthorized reconnaissance.

## Evidence

Packet capture: port-scan-investigation.pcapng

## Final Verdict

Authorized laboratory simulation.

The observed network behavior was consistent with
port scanning and network service discovery activity.

No actual security compromise was established.
