# Briana Forbes

**Network engineer · Baltimore, MD**

I design and support enterprise networks: routing, switching, firewalls, wireless, and VPN, plus the monitoring and documentation that keep them running. Six years in, most of the work is the same shape — make the path correct, make the policy correct, and make the failure obvious before users have to report it.

Cisco **CCNA** · CompTIA **Security+** · B.S. Computer Science in progress · Associate degree in Cyber Security

```
briana @ edge
  site      Baltimore, MD
  role      network engineer
  focus     routing · firewalls · 24x7 operations
  status    up
```

## What I spend my time on

| Domain | The work |
| --- | --- |
| Routing and WAN | BGP, OSPF, EIGRP, QoS, VRF, and policy-based routing. Circuit troubleshooting with carriers when the handoff is the problem. |
| Firewalls | Palo Alto NGFW and Panorama, Cisco ASA and FTD, Meraki MX, Check Point, and SonicWall. Policy, connectivity, and day-to-day operations. |
| Campus and wireless | Cisco Catalyst, Aruba, and Extreme. VLANs, trunking, STP, LACP, LLDP/CDP, and wireless. Cisco ISE for network access control. TACACS+ and RADIUS for device administration. |
| VPN | Site-to-site and remote access: IPsec, SSL/TLS, GRE, and DMVPN, including where the tunnel lands relative to routing and the firewall. |
| Operations | 24×7 monitoring, incident bridges, change control, and ServiceNow. Clear status, an ETA, and a record of what actually fixed it. |
| Visibility | Grafana, Splunk, SolarWinds, Cisco DNA Center, Wireshark, and ScienceLogic. Python for configuration backups, asset tracking, validation, and dashboards. |
| Cloud and IP services | AWS VPC and network ACLs, Azure VNet and NSGs, VMware Cloud on AWS. Infoblox for DNS, DHCP, and IPAM. |

## How a path gets built

```mermaid
flowchart LR
  wan[Circuits and WAN]
  edge[Firewall and VPN edge]
  core[Core and distribution]
  access[Access and wireless]
  users[Users and applications]
  ops[Monitoring and change control]

  wan --> edge --> core --> access --> users
  edge --- ops
  core --- ops
```

Reachability, policy, and visibility are one design. A tunnel that comes up, a route that prefers the wrong exit, or an alert that fires after the users already called are three different failures. I treat them as one system.

## Right now

- 24×7 technology operations for healthcare and research networks: interface, routing, latency, and firewall-impact triage before escalation, plus carrier tickets when the circuit is the fault.
- Campus builds and standardization: switches, wireless, firewalls, diagrams, and the procedure the next person can follow.
- A B.S. in Computer Science, with Python aimed at backups, validation, and monitoring instead of one-off console work.

## This GitHub

The public repositories are Java and Android coursework from the computer science program (`SimpleTodo`, `Flixster`, `Calendar`, `SimpleTweet`, and related labs). They are school projects.

Network automation, diagrams, and lab notes will land here as I publish them. If you are looking for firewall, routing, or operations work, start with this page.

## Certifications and education

- Cisco Certified Network Associate (CCNA)
- CompTIA Security+
- Associate degree, Cyber Security and Business Management
- Bachelor of Science, Computer Science — in progress

---

Open to conversations about enterprise networking, firewall operations, and how a NOC actually runs.
