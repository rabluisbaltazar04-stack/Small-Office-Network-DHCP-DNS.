# Small Office Network with DHCP and DNS

A two-subnet office network built in Cisco Packet Tracer. A router connects two LANs, and a single server on the first LAN provides DHCP, DNS, and HTTP for both.

## Overview

| Item | Details |
|---|---|
| Tool | Cisco Packet Tracer |
| Devices | 1 router, 2 switches, 1 server, 4 PCs |
| Services | DHCP, DNS, HTTP (on the server) |
| Key feature | `ip helper-address` so LAN2 hosts get addresses from the DHCP server on LAN1 |

## Topology

![Topology](screenshots/topology.png)

```
                 Router
         Gig0/0          Gig0/1
            |               |
        Switch (LAN1)   Switch (LAN2)
        /     |    \       /      \
   Server    PC0   PC1   PC2      PC3
```

## IP addressing plan

| Network | Device | Address | Assignment |
|---|---|---|---|
| LAN1 192.168.1.0/24 | Router Gig0/0 (gateway) | 192.168.1.1 | Static |
| | Server (DHCP, DNS, HTTP) | 192.168.1.10 | Static |
| | PC0, PC1 | 192.168.1.100 and up | DHCP |
| LAN2 192.168.2.0/24 | Router Gig0/1 (gateway) | 192.168.2.1 | Static |
| | PC2, PC3 | 192.168.2.100 and up | DHCP |

Subnet mask for both networks: 255.255.255.0

## Configuration

### Router (CLI)

```
enable
configure terminal
interface g0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
 exit
interface g0/1
 ip address 192.168.2.1 255.255.255.0
 ip helper-address 192.168.1.10
 no shutdown
 end
write memory
```

The `ip helper-address` on `g0/1` forwards DHCP requests from LAN2 to the DHCP server on LAN1.

### Server

**Static IP:** 192.168.1.10, mask 255.255.255.0, gateway 192.168.1.1

**DHCP pools**

| | LAN1 | LAN2 |
|---|---|---|
| Default gateway | 192.168.1.1 | 192.168.2.1 |
| DNS server | 192.168.1.10 | 192.168.1.10 |
| Start IP | 192.168.1.100 | 192.168.2.100 |
| Subnet mask | 255.255.255.0 | 255.255.255.0 |

**DNS records (A records)**

| Name | Address |
|---|---|
| cisco.com | 192.168.1.10 |

**HTTP:** web pages hosted on the server, opened from PCs by name or IP (for example `http://cisco.com` or `http://192.168.1.10`).

## Verification

- `show ip interface brief` on the router shows both interfaces up with the correct addresses.
- `ipconfig /all` on a LAN1 PC and a LAN2 PC shows an address from the right pool, the correct gateway, and DNS server 192.168.1.10.
- Ping works between hosts on different LANs through the router.
- The server's web page opens by name from both LANs.

![Router interfaces](screenshots/router-show-ip-int-brief.png)
![LAN1 PC](screenshots/pc-lan1-ipconfig.png)
![LAN2 PC](screenshots/pc-lan2-ipconfig.png)
![Cross-LAN ping](screenshots/ping-cross-lan.png)
![Web page from LAN2](screenshots/web-from-lan2.png)

## Troubleshooting

### 1. DHCP fails on LAN2 without the helper address

- **Test:** removed `ip helper-address` from `g0/1`, then ran `ipconfig /release` and `ipconfig /renew` on LAN2 PCs.
- **Symptom:** "DHCP request failed" and no IP address on the LAN2 PCs, while LAN1 kept working.
- **Cause:** DHCP requests are broadcasts, and a router does not forward broadcasts. Without the helper address, the requests never reached the server on LAN1.
- **Fix:** restored `ip helper-address 192.168.1.10` on `g0/1`, then renewed the leases. The PCs received 192.168.2.x addresses again.

### 2. Name resolution failed on LAN2

- **Symptom:** LAN2 PCs could not resolve `cisco.com` ("could not find host").
- **Finding:** `ipconfig /all` showed DNS server 192.168.2.10 instead of 192.168.1.10.
- **Cause:** the DNS server address in the LAN2 DHCP pool was wrong, so LAN2 hosts asked a server that does not exist.
- **Fix:** corrected the DNS server in the LAN2 pool on the DHCP server, renewed the leases, and confirmed name resolution.

## What I learned

- A router separates broadcast domains, so DHCP across subnets needs `ip helper-address` to relay requests as unicast to the DHCP server.
- A device's default gateway is the router interface on its own network.
- An address starting with 169.254 (APIPA) means the host did not get an address from DHCP.
- If pinging by IP works but pinging by name fails, check DNS first.
- Hosts only pick up changed DHCP settings after they renew their lease.

## Files
small-office-network.pkt: the Packet Tracer file
screenshots/: images used in this README

- `small-office-network.pkt`: the Packet Tracer file
- `screenshots/`: images used in this README
