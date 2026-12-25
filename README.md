# Multi-Protocol Network Design in Cisco Packet Tracer

A simulated network of 14 subnets that runs three routing protocols together, with central services and access controls.

Computer Networks (CS-3001) final project, FAST NUCES Islamabad.

**Tools:** Cisco Packet Tracer, Cisco IOS

## What I built

| Area | Setup |
|---|---|
| Addressing | VLSM subnetting for every network and router link |
| Routing | EIGRP, OSPF, and RIP v2, with route redistribution between them |
| Services | DHCP, DNS, mail, FTP, and web servers |
| Internet access | NAT on two routers |

## Security rules

Access control lists (ACLs) limit who can reach each service:

- **FTP server:** only Network G can connect and upload files
- **Web server:** blocked for all of Network D and for three specific devices in other networks

Mail accounts are set up for Networks H and I.

## Open it

1. Install [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. Open `23i2046.pkt`.

The full report, with configuration steps and test screenshots, is in [`23i2046.pdf`](23i2046.pdf).

## What I learned

- Sharing routes between protocols that measure paths differently
- Writing ACLs that block the right devices without affecting others
- Planning address ranges so that DHCP works across many subnets

## Author

Fatima Naeem
