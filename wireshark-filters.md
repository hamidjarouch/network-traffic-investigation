# Wireshark Display Filter Library

## Basic Protocol Filters

| Filter | Purpose |
|---|---|
| tcp | TCP traffic |
| udp | UDP traffic |
| dns | DNS traffic |
| http | HTTP traffic |
| tls | Encrypted TLS traffic |
| icmp | ICMP traffic |
| arp | ARP traffic |

## IP Address Filters

| Filter | Purpose |
|---|---|
| ip.addr == 192.168.1.10 | Traffic involving an IP |
| ip.src == 192.168.1.10 | Source IP |
| ip.dst == 192.168.1.10 | Destination IP |
| ip.addr == 127.0.0.1 | Localhost traffic |

## Port Filters

| Filter | Purpose |
|---|---|
| tcp.port == 443 | HTTPS-related TCP traffic |
| tcp.port == 80 | HTTP-related TCP traffic |
| udp.port == 53 | DNS-related UDP traffic |
| tcp.port == 22 | SSH-related traffic |

## Security Investigation Filters

| Filter | Purpose |
|---|---|
| tcp.flags.syn == 1 && tcp.flags.ack == 0 | Initial connection attempts |
| tcp.flags.reset == 1 | TCP reset packets |
| tcp.analysis.retransmission | TCP retransmissions |
| dns.flags.response == 0 | DNS queries |
| dns.flags.rcode == 3 | Nonexistent DNS domains |
| tls.handshake.type == 1 | TLS Client Hello |
| tls.handshake.extensions_server_name | TLS server name indication |

## SOC Investigation Workflow

1. Identify suspicious network activity.
2. Filter relevant IP addresses.
3. Analyze targeted ports.
4. Inspect TCP flags.
5. Investigate DNS and TLS activity.
6. Correlate findings with SIEM logs.
7. Document investigation results.

## Important Note

Individual network indicators do not necessarily
confirm malicious activity. Additional context and
correlation are required.

This reference was created for educational SOC
laboratory investigations.
