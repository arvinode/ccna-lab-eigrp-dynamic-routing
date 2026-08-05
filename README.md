# EIGRP Multi-Router Lab (Cisco Packet Tracer)

A 4-router EIGRP topology built and verified in Cisco Packet Tracer, demonstrating
dynamic routing convergence across serial WAN links with LAN segments on each router.

## Topology

![Topology](topology/topology.png)

- 4x Cisco 1941 routers (Router0–Router3) connected in a ring via serial links
- Each router has one LAN (PC) segment on Gig0/0
- Routing protocol: **EIGRP AS 1**

## Network Plan

| Router  | LAN (Gig0/0)     | Serial Links                              |
|---------|------------------|--------------------------------------------|
| Router0 | 192.168.1.0/24   | 10.0.0.0/24 (↔R1), 40.0.0.0/24 (↔R3)        |
| Router1 | 192.168.2.0/24   | 10.0.0.0/24 (↔R0), 20.0.0.0/24 (↔R2)        |
| Router2 | 192.168.3.0/24   | 20.0.0.0/24 (↔R1), 30.0.0.0/24 (↔R3)        |
| Router3 | 192.168.4.0/24   | 30.0.0.0/24 (↔R2), 40.0.0.0/24 (↔R0)        |

PC addressing: see [`configs/pc-addressing.txt`](configs/pc-addressing.txt)

## Repository Structure

```
eigrp-lab/
├── README.md
├── topology/
│   └── topology.png          # Packet Tracer topology screenshot
├── configs/
│   ├── router0.txt            # Router0 CLI configuration
│   ├── router1.txt            # Router1 CLI configuration
│   ├── router2.txt            # Router2 CLI configuration
│   ├── router3.txt            # Router3 CLI configuration
│   └── pc-addressing.txt      # End-device IP/gateway table
└── verification/
    └── ping-results.txt       # Cross-network ping tests confirming convergence
```

## How It Was Configured

Each router was configured with its interface IPs and advertised into EIGRP process 1
using the directly connected network addresses. Example (Router0):

```
en
conf t
int g0/0
 ip add 192.168.1.1 255.255.255.0
 no sh
ex
int s0/1/0
 ip add 10.0.0.1 255.255.255.0
 no sh
ex
router eigrp 1
 net 192.168.1.0
 net 10.0.0.0
do write
```

Full configs for all four routers are in [`configs/`](configs/).

## Verification

After configuration, EIGRP neighbor adjacencies formed across all serial links and
full reachability was confirmed between PCs on different LANs (see
[`verification/ping-results.txt`](verification/ping-results.txt)).

## Tools

- Cisco Packet Tracer
