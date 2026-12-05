# Network Traffic Analysis Report

## Investigation Information

- Analyst: SOC Analyst Trainee
- Environment: Kali Linux / VirtualBox
- Analysis Tool: Wireshark
- Investigation Type: Network Security Monitoring
- Classification: Educational Laboratory

## Investigation Objective

Analyze network communications, identify common protocols,
and recognize potentially suspicious network activity.

## Investigation Methodology

1. Capture network traffic using Wireshark.
2. Identify source and destination IP addresses.
3. Apply protocol-specific display filters.
4. Examine connection establishment.
5. Investigate external IP addresses.
6. Identify controlled port scanning activity.

## Protocol Analysis

| Protocol | Investigation Purpose |
|---|---|
| DNS | Domain name resolution |
| TCP | Connection establishment |
| TLS | Encrypted communications |
| HTTP | Unencrypted web traffic |
| ICMP | Network connectivity |

## Security Indicators

Potential indicators investigated during network analysis:

- Repeated TCP SYN packets.
- TCP RST responses.
- Connections targeting multiple destination ports.
- External IP addresses requiring reputation checks.

## Investigation Findings

The controlled laboratory demonstrated how repeated
connection attempts can indicate port scanning activity.

Network protocol analysis provided context for
distinguishing normal communications from suspicious
network behavior.

## Recommended SOC Actions

- Validate source and destination IP addresses.
- Review connection frequency.
- Investigate IP reputation.
- Correlate findings with firewall and SIEM logs.
- Document and escalate confirmed suspicious activity.

## Conclusion

This laboratory provided practical experience in
packet analysis, network monitoring, threat identification,
and foundational SOC investigation techniques.

All activities were conducted for educational purposes
within an authorized environment.
