<div align="center">

# Briana Forbes

**Network Engineer · Baltimore, MD**

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=22&duration=2800&pause=900&color=3DDC97&center=true&vCenter=true&width=780&height=46&lines=Routing+%C2%B7+firewalls+%C2%B7+24%C3%977+operations;Python+and+AI+network+automation;Path+correct+%C2%B7+policy+correct" alt="Routing, firewalls, 24x7 operations, Python and AI automation" />

<br>

<img src="https://img.shields.io/badge/CCNA-Cisco-3DDC97?style=flat-square&labelColor=12151C" alt="CCNA" />
<img src="https://img.shields.io/badge/Security%2B-CompTIA-F5A524?style=flat-square&labelColor=12151C" alt="Security+" />
<img src="https://img.shields.io/badge/Python-automation-3DDC97?style=flat-square&labelColor=12151C" alt="Python" />
<img src="https://img.shields.io/badge/AI-platforms-F5A524?style=flat-square&labelColor=12151C" alt="AI platforms" />
<img src="https://img.shields.io/badge/NOC-24x7-8B9BB4?style=flat-square&labelColor=12151C" alt="24x7 NOC" />

</div>

<br>

```
briana @ noc
  site        Baltimore, MD
  role        network engineer
  automation  python + ai platforms
  focus       routing · firewalls · 24x7
  status      up
```

I design and support enterprise networks: routing, switching, firewalls, wireless, and VPN, plus the monitoring and documentation that keep them running. Six years in, most of the work is the same shape. Make the path correct, make the policy correct, and make the failure obvious before users have to report it.

Cisco **CCNA** · CompTIA **Security+** · B.S. Computer Science in progress · Associate degree in Cyber Security

<div align="center">

<img src="https://img.shields.io/badge/01-AUTOMATION-3DDC97?style=flat-square&labelColor=12151C" alt="Automation" />

</div>

## Network automation platforms

I have built network automation platforms in Python, with AI in the workflow. They take the repeatable work off the console: configuration backups, validation before a change, asset tracking, and monitoring that shows the path is wrong before a user calls.

Those platforms are part of the operations work. They are not the Java and Android coursework listed further down.

<div align="center">

<img src="https://img.shields.io/badge/02-THE%20NETWORK-8B9BB4?style=flat-square&labelColor=12151C" alt="The network" />

</div>

## What I spend my time on

| Domain | The work |
| --- | --- |
| Routing and WAN | BGP, OSPF, EIGRP, QoS, VRF, and policy-based routing. Circuit troubleshooting with carriers when the handoff is the problem. |
| Firewalls | Palo Alto NGFW and Panorama, Cisco ASA and FTD, Meraki MX, Check Point, and SonicWall. Policy, connectivity, and day-to-day operations. |
| Campus and wireless | Cisco Catalyst, Aruba, and Extreme. VLANs, trunking, STP, LACP, LLDP/CDP, and wireless. Cisco ISE for network access control. TACACS+ and RADIUS for device administration. |
| VPN | Site-to-site and remote access: IPsec, SSL/TLS, GRE, and DMVPN, including where the tunnel lands relative to routing and the firewall. |
| Operations | 24×7 monitoring, incident bridges, change control, and ServiceNow. Clear status, an ETA, and a record of what actually fixed it. |
| Visibility | Grafana, Splunk, SolarWinds, Cisco DNA Center, Wireshark, and ScienceLogic. |
| Cloud and IP services | AWS VPC and network ACLs, Azure VNet and NSGs, VMware Cloud on AWS. Infoblox for DNS, DHCP, and IPAM. |

<div align="center">

<img src="https://img.shields.io/badge/03-PATH-F5A524?style=flat-square&labelColor=12151C" alt="Path" />

</div>

## How a path gets built

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': {'background': '#0E1116', 'primaryColor': '#161B22', 'primaryTextColor': '#3DDC97', 'primaryBorderColor': '#3DDC97', 'lineColor': '#8B9BB4', 'secondaryColor': '#161B22', 'tertiaryColor': '#161B22', 'textColor': '#8B9BB4'}}}%%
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

  style wan fill:#12151C,stroke:#8B9BB4,color:#8B9BB4
  style edge fill:#12151C,stroke:#3DDC97,color:#3DDC97
  style core fill:#12151C,stroke:#3DDC97,color:#3DDC97
  style access fill:#12151C,stroke:#8B9BB4,color:#8B9BB4
  style users fill:#12151C,stroke:#8B9BB4,color:#8B9BB4
  style ops fill:#12151C,stroke:#F5A524,color:#F5A524
```

Reachability, policy, and visibility are one design. A tunnel that comes up, a route that prefers the wrong exit, or an alert that fires after the users already called are three different failures. I treat them as one system.

## Right now

- 24×7 technology operations for healthcare and research networks: interface, routing, latency, and firewall-impact triage before escalation, plus carrier tickets when the circuit is the fault.
- Campus builds and standardization: switches, wireless, firewalls, diagrams, and the procedure the next person can follow.
- Network automation platforms in Python and AI, covering backups, validation, asset tracking, and monitoring.
- A B.S. in Computer Science, in progress.

## This GitHub

The public repositories are Java and Android coursework from the computer science program (`SimpleTodo`, `Flixster`, `Calendar`, `SimpleTweet`, and related labs). They are school projects.

The automation platforms are not in those repositories. If you are looking for firewall, routing, or operations work, start with this page.

## Certifications and education

- Cisco Certified Network Associate (CCNA)
- CompTIA Security+
- Associate degree, Cyber Security and Business Management
- Bachelor of Science, Computer Science — in progress

---

Open to conversations about enterprise networking, firewall operations, network automation, and how a NOC actually runs.
