Fire Home: Enterprise Real Estate Network Infrastructure

Capstone project | DIGILIANS Initiative, Ministry of Communications and Information Technology | 2026

Tool: Cisco Packet Tracer

Overview

Design and implementation of a complete multi-site network infrastructure for Fire Home, a real estate company. The network connects a head office and two branches, with the physical and logical design covering departments, network rooms, device placement, and users.

Network design
Three sites: head office and two branches
21 VLANs across the sites, separating departments such as Legal, Engineering, HR, Finance, IT, Management, Data Center, CS, Reception, Sales, and Marketing
IPv4 addressing in the 10.0.0.0 range, using VLSM with /26 and /27 subnets sized to each department
Physical and logical topologies documented as network diagrams
What I implemented
VLAN segmentation to isolate departments and improve security
Inter-VLAN routing for controlled communication between VLANs
Trunking and Spanning Tree Protocol (STP) for the switching layer
HSRP for first-hop gateway redundancy on the VLANs
OSPF as the dynamic routing protocol connecting the sites
Dual-ISP connectivity (Vodafone and WE)
PAT (Port Address Translation) so internal devices reach the internet through a public IP
Site-to-Site VPN to securely connect the network locations
Network services: DHCP, DNS, FTP
Wireless network with access points and a separate SSID for each department
IoT devices integrated as part of the network design
Security
SSH for device management, restricted to the IT department with an ACL
AAA for access control
Port security on switch ports
Encrypted passwords and login banners on network devices
Testing and troubleshooting

End-to-end connectivity was tested between network segments, devices, and services, and configuration issues were troubleshot and fixed along the way.

Network diagrams
Physical topology

Physical topology

Logical topology

Logical topology

Repository contents
FireHome.pkt: the Packet Tracer project file
physical-topology.png and logical-topology.png: network diagrams
Skills demonstrated

IP addressing and VLSM, VLANs, inter-VLAN routing, trunking, STP, HSRP, OSPF, NAT/PAT, ACLs, SSH, AAA, port security, Site-to-Site VPN, DHCP, DNS, FTP, wireless networking, network documentation, and troubleshooting.
