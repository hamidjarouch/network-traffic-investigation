# Network Traffic Investigation

## Project Overview

A hands-on network security laboratory focused on network traffic analysis, threat identification, and port scan detection using Wireshark and Nmap.

The project demonstrates foundational network investigation skills relevant to a Junior SOC Analyst role.

## Tools & Technologies

- Wireshark
- Nmap
- Kali Linux
- VirtualBox
- VirusTotal
- IPinfo
- TCP/IP, DNS, HTTP and TLS

## Laboratory Activities

### 1. Network Traffic Analysis

- Captured live network traffic.
- Analyzed source and destination IP addresses.
- Investigated DNS queries.
- Examined TCP three-way handshakes.
- Analyzed encrypted TLS connections.
- Explored Server Name Indication (SNI).

### 2. Threat Intelligence

Investigated external network connections using IPinfo and VirusTotal.

Analyzed IP ownership, reputation and potential security risks.

### 3. Port Scan Detection

Performed an authorized TCP port scan against a local laboratory machine.

| Parameter | Value |
|---|---|
| Source IP | 127.0.0.1 |
| Target IP | 127.0.0.1 |
| Port Range | 8000-8020 |
| Scan Type | TCP Connect Scan |
| Detection Tool | Wireshark |

Identified repeated TCP SYN requests and TCP RST responses associated with the controlled port scan.

### 4. Evidence Collection

Captured and saved network traffic in PCAPNG format for further investigation.

## Skills Demonstrated

- Network Traffic Analysis
- Packet Capture
- Network Protocol Analysis
- Port Scan Detection
- IP Reputation Analysis
- Threat Intelligence
- Network Security Monitoring
- Evidence Collection

## Investigation Conclusion

The laboratory demonstrated how network traffic can be captured, filtered and investigated to distinguish expected network activity from potentially suspicious behavior.

## Disclaimer

All scanning activities were performed against an authorized local laboratory environment. This project was created for educational purposes.
