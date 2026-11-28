# Wireshark Packet Analysis

Hands-on packet capture and analysis on my own home network using Wireshark.
Each experiment lists the filter used, what I ran, and what I observed.

## 1. DNS
**Filter:** `dns` | **Command:** `nslookup google.com`

![DNS](screenshots/dns.png)

- Query and response share the same Transaction ID (0x0002)
- DNS runs over UDP port 53
- A record returns IPv4, AAAA returns IPv6
- Response TTL was 7 seconds (how long the answer may be cached)

## 2. ARP
**Filter:** `arp`

![ARP](screenshots/arp.png)

- Request (opcode 1) asks "Who has 192.168.0.103?", reply (opcode 2) gives the MAC address
- Observed a unicast request (router refreshing its cache entry)
- MAC addresses hidden for privacy

## 3. ICMP
**Filter:** `icmp` | **Commands:** `ping 8.8.8.8`, `tracert 8.8.8.8`

![ICMP](screenshots/icmp.png)

- Echo request (Type 8) and echo reply (Type 0) pairs, outgoing TTL 128
- Traceroute sends TTL 1, 2, 3... and each router answers with Time-to-live exceeded (Type 11)
- 8.8.8.8 was reached in 12 hops

## 4. UDP
**Filter:** `udp`

![UDP](screenshots/udp.png)

- UDP header has only four fields: source port, destination port, length, checksum (8 bytes)
- No handshake or sequence numbers, unlike TCP
- Most traffic while streaming video was QUIC over UDP port 443

## 5. TCP (observation)
**Filter:** `tcp.flags.syn==1`

- Observed SYN and SYN-ACK exchanges to port 80 and 443
- SYNs to one server on port 80 got no reply and were retransmitted with
  increasing gaps (about 1, 2 and 4 seconds), while port 443 to the same
  host succeeded. This points to port-specific filtering rather than a host-down problem.

## Tools
Wireshark, Windows Command Prompt (nslookup, ping, tracert)
