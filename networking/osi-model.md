# The OSI Model

> A 7-layer model that describes how data travels across a network, plus how it compares to the TCP/IP model.

**Date:** 2026-10-24
**Source(s):** (e.g. Professor Messer, Cloudflare Learning Center)
**Tags:** `networking` `osi` `tcp-ip` `fundamentals`

## What it is
The OSI model splits network communication into 7 layers. Each layer has one job and talks only to the layers directly above and below it. It helps me understand how networks work, troubleshoot problems, and see where different attacks happen.

## How it works

### The 7 layers
| # | Layer | What it does | Examples | Typical attack |
| :-- | :-- | :-- | :-- | :-- |
| 7 | Application | Network services for user programs | HTTP, DNS, SMTP, FTP | SQL injection, phishing |
| 6 | Presentation | Data format, encryption, compression | TLS, JPEG | Weak encryption, SSL stripping |
| 5 | Session | Starts, keeps and ends conversations | RPC, NetBIOS | Session hijacking |
| 4 | Transport | End-to-end delivery and ports | TCP, UDP | SYN flood, port scanning |
| 3 | Network | Addressing and routing | IP, ICMP, routers | IP spoofing, ping flood |
| 2 | Data Link | Local delivery with MAC addresses | Ethernet, Wi-Fi, switches, ARP | ARP spoofing, MAC flooding |
| 1 | Physical | Raw bits over cable or radio | Cables, Wi-Fi radio, hubs | Wiretapping, rogue devices |

**Data units:** bits (L1), frames (L2), packets (L3), segments or datagrams (L4), data (L5 to 7).

### Encapsulation
When I send data, it moves down from Layer 7 to Layer 1. Each layer adds its own header around the data. The receiver reverses the process, moving up from Layer 1 to Layer 7.

### TCP/IP model
| TCP/IP layer | OSI layers |
| :-- | :-- |
| Application | 7, 6, 5 |
| Transport | 4 |
| Internet | 3 |
| Network Access | 2, 1 |

The OSI model is mainly for learning and troubleshooting. The TCP/IP model is the one the internet actually uses.

### My memory trick
*(Write your own phrase for the 7 layers here.)*

## Example I ran
```bash
ip a                         # Layer 2/3: addresses
ping -c 4 example.com        # Layer 3: IP / ICMP
ss -tuln                     # Layer 4: ports
curl -I https://example.com  # Layer 7: HTTP
```

## Mistakes and surprises
- *I kept mixing up Layer 5 and 6 until I found a memory trick.*
- *I was surprised that a protocol like TLS does not fit neatly into one layer.*

## Security angle
- Each layer has its own attacks: phishing and injection at Layer 7, SYN floods at Layer 4, IP spoofing at Layer 3, ARP spoofing at Layer 2, and physical tampering at Layer 1.
- **Defense in depth:** security tools work at different layers (firewalls at Layers 3 and 4, web application firewalls at Layer 7, encryption at Layer 6), so protecting one layer isn't enough.
- **Troubleshooting:** working through layers in order (physical first, then network, then application) helps find the real cause of a problem quickly.

## Key takeaways
- The 7 layers from bottom to top are Physical, Data Link, Network, Transport, Session, Presentation, Application.
- Data is encapsulated going down and decapsulated going up.
- TCP/IP has 4 layers and maps onto the OSI layers.
- Different attacks target different layers, so defense needs several layers.

## Questions I still have
- What is the difference between a switch, a router and a hub?
- How does the TCP three-way handshake work at Layer 4?
- Where exactly does TLS fit in the layers?
