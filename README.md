\# K2 Base Camp Smart Network



CEN-223 Computer Communication and Networks, Semester Project, Bahria University H11 Campus, Islamabad.



Instructor: Engr. Muhammad Faisal Zia



Group: Javeria Lodhi (09-131242-033) and Hadia (09-131242-025), BSE-5A



\## Overview



A segmented, secure and fault-tolerant network for a high-altitude expedition base camp at K2, connected to a control room in Skardu. Designed and tested in Cisco Packet Tracer.



\## Features



| Feature | Details |

|---|---|

| VLANs and trunks | Admin (10), Rescue (20), Monitoring (30), Guest (40) with 802.1Q trunks |

| VLSM addressing | 192.168.10.0/24 split into /26, /27, /27 and /28 subnets |

| Inter-VLAN routing and DHCP | SVIs and DHCP pools on the Layer 3 core switch K2-CORE |

| OSPF with link redundancy | Satellite link (cost 10) as primary, radio link through Concordia (cost 100) as backup |

| Extended ACLs | RESCUE-IN, MON-IN and GUEST-IN on K2-CORE |

| Port security | Sticky MAC on Admin and Guest access ports |

| Hardening and SSH | Enable secret, SSH v2, login banner, unused ports shut |

| DNS and web page | skardu.control on the City Control server |

| Guest Wi-Fi | WPA2-PSK (AES) access point on the Guest switch, VLAN 40 |



\## Addressing



| VLAN | Subnet | Gateway |

|---|---|---|

| 40 Guest | 192.168.10.0/26 | 192.168.10.1 |

| 20 Rescue | 192.168.10.64/27 | 192.168.10.65 |

| 30 Monitoring | 192.168.10.96/27 | 192.168.10.97 |

| 10 Admin | 192.168.10.128/28 | 192.168.10.129 |

| Skardu Control LAN | 192.168.30.0/24 | 192.168.30.1 |



\## Structure



| Folder or file | Contents |

|---|---|

| K2\_BaseCamp\_Network.pkt | Cisco Packet Tracer topology |

| configs/ | Running configuration of every device (9 files) |

| screenshots/ | Test evidence, numbered by topic |

| docs/ | Project proposal |

| report/ | Final report and presentation |



\## Screenshot index



| Prefix | Topic |

|---|---|

| 01 | Topology |

| 02 | VLANs |

| 03 | Trunks, SVIs and DHCP |

| 04 | DNS and web page |

| 05 | OSPF routes |

| 06 | Failover and recovery |

| 07 | ACLs and guest isolation |

| 08 | Port security and rogue device test |

| 09 | Hardening and SSH |

| 10 | Guest Wi-Fi |

| 11 | Monitoring ACL test |



\## Work Division



| Javeria Lodhi | Hadia |

|---|---|

| Topology, VLSM plan, VLANs and trunks | Routers and OSPF with the backup link |

| DHCP and inter-VLAN routing on K2-CORE | Extended ACLs and security tests |

| DNS and web page on the City server | Port security and device hardening |

| Host addressing and connectivity tests | Failover and recovery tests |

| | Guest Wi-Fi with WPA2 |



Together: report, presentation, final .pkt file, configuration files and viva preparation.



\## How to open



Open K2\_BaseCamp\_Network.pkt in Cisco Packet Tracer. Device configurations are also available as text in configs/.

