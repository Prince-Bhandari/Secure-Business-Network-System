<div align="center">

# 🛡️ Secure Company Network System Design

**A redundant, segmented and firewall-protected enterprise network for a 600-employee company, designed and implemented end-to-end in Cisco Packet Tracer.**

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-049fd9?style=for-the-badge&logo=cisco&logoColor=white)
![OSPF](https://img.shields.io/badge/Routing-OSPF-1f6feb?style=for-the-badge)
![HSRP and LACP](https://img.shields.io/badge/High%20Availability-HSRP%20%2B%20LACP-2da44e?style=for-the-badge)
![Cisco ASA](https://img.shields.io/badge/Firewall-ASA%205506--X-d73a49?style=for-the-badge)
![WLAN and VoIP](https://img.shields.io/badge/Services-WLAN%20%2B%20VoIP-8957e5?style=for-the-badge)

[Overview](#overview) · [Topology](#topology) · [Requirements](#requirements-coverage) · [Addressing](#addressing-plan) · [Implementation](#implementation) · [Verification](#verification) · [Further Work](#further-work)


</div>

---

## Overview

A cloud-solutions company with roughly **600 employees** is moving into a **new three-floor building** and needs a network that is secure, highly available and ready to grow. This repository documents my implementation of that case study: a complete enterprise network, from the Internet edge down to the access ports, built step by step in Cisco Packet Tracer.

I learned each technology hands-on and implemented it in the lab before combining everything into one working topology: VLAN segmentation, LACP EtherChannel, HSRP, OSPF, zone-based ASA firewalling with NAT, a wireless LAN controller and VoIP.
### At a glance

| Area | Summary |
|---|---|
| **Scenario** | Floor 1: Sales & Marketing, HR & Logistics · Floor 2: Finance & Accounts, Admin & Public Relations · Floor 3: ICT and the server room |
| **Internet edge** | 2 ISPs (Jio, Airtel) · 2 Cisco ASA 5506-X firewalls, each dual-homed to both ISPs · primary default route with a floating-static backup |
| **Campus core** | 2 Catalyst 3650 multilayer switches · per-VLAN HSRP load sharing · 3-link LACP EtherChannel · OSPF |
| **Access layer** | 6 Catalyst 2960 switches (5 departments + server farm) · 6 VLANs · PortFast + BPDU Guard · black-hole VLAN for unused ports |
| **Security zones** | Inside (level 100) · DMZ (level 70) · Outside (level 0) |
| **Services** | Central DHCP with relay · DNS · RADIUS · WLC 2504 with 5 lightweight APs and 4 SSIDs · VoIP with 10 IP phones |
| **Management** | SSH v2 only · standard ACL limits access to the management VLAN |

---

## Topology

<p align="center">
  <img src="docs/images/topology-part-1.png" alt="Topology part 1: Internet, ISPs, perimeter firewalls, DMZ and core switches" width="100%">
</p>
<p align="center"><em>Part 1: Internet cloud, ISPs, perimeter firewalls, DMZ and the HSRP / LACP core</em></p>

<p align="center">
  <img src="docs/images/topology-part-2.png" alt="Topology part 2: core uplinks, floors 1 to 3, server farm, wireless controller and voice gateway" width="100%">
</p>
<p align="center"><em>Part 2: Core uplinks, the three floors, the server farm, wireless controller and voice gateway</em></p>

### Logical view

```mermaid
flowchart TB
    USERS["Remote Internet users<br/>8.0.0.10 · 8.0.0.20"]
    CLOUD(("Internet<br/>8.0.0.0/8"))
    ISP1["Jio Business ISP<br/>Cisco 2911"]
    ISP2["Airtel Business ISP<br/>Cisco 2911"]

    subgraph PERIMETER["Perimeter · Cisco ASA 5506-X"]
        FW1["PERIMETER-FW1"]
        FW2["PERIMETER-FW2"]
    end

    subgraph DMZZONE["DMZ · 10.11.11.0/27 · level 50"]
        DMZSW["DMZ-SW"]
        DMZSRV["FTP · Web · Email · App · NAS"]
    end

    subgraph CORE["Campus core · Catalyst 3650 · HSRP + OSPF"]
        CSW1["CORE-SW1"]
        CSW2["CORE-SW2"]
    end

    subgraph ACCESSLAYER["Access layer · Catalyst 2960"]
        ACC["5 department switches<br/>Sales · HR · Finance · Admin · ICT<br/>PCs · printers · IP phones · LAPs"]
        SRV["SERVER-SW<br/>DHCP · DNS · RADIUS<br/>WLC 2504 · Voice gateway 2811"]
    end

    USERS --- CLOUD
    CLOUD ---|"20.20.20.0/30"| ISP1
    CLOUD ---|"30.30.30.0/30"| ISP2
    ISP1 --- FW1
    ISP1 --- FW2
    ISP2 --- FW1
    ISP2 --- FW2
    FW1 --- DMZSW
    DMZSW --- DMZSRV
    FW1 --- CSW1
    FW1 --- CSW2
    FW2 --- CSW1
    FW2 --- CSW2
    CSW1 ---|"LACP EtherChannel × 3"| CSW2
    CSW1 --- ACC
    CSW2 --- ACC
    CSW1 --- SRV
    CSW2 --- SRV

    classDef isp fill:#fbcfe8,stroke:#be185d,color:#111827
    classDef fw fill:#fde68a,stroke:#b45309,color:#111827
    classDef core fill:#d1d5db,stroke:#374151,color:#111827
    classDef dmz fill:#ddd6fe,stroke:#6d28d9,color:#111827
    classDef edge fill:#cffafe,stroke:#0e7490,color:#111827
    class ISP1,ISP2 isp
    class FW1,FW2 fw
    class CSW1,CSW2 core
    class DMZSW,DMZSRV dmz
    class USERS,CLOUD edge
```
---
<img width="2668" height="1934" alt="Network Topology Design" src="https://github.com/user-attachments/assets/45f9256e-a482-4bd0-a001-f2134fba9680" />

### Devices

| Role | Model | Qty | Names |
|---|---|---|---|
| ISP routers | Cisco 2911 | 2 | ***JIO-BUSINESS-ISP***, ***AIRTEL-BUSINESS-ISP*** |
| Perimeter firewalls | Cisco ASA 5506-X | 2 | ***PERIMETER-FW1***, ***PERIMETER-FW2*** |
| Core multilayer switches | Catalyst 3650-24PS | 2 | ***CORE-SW1***, ***CORE-SW2*** |
| Access and DMZ switches | Catalyst 2960-24TT | 7 | ***SALES-SW***, ***HR-SW***, ***FIN-SW***, ***ADMIN-SW***, ***ICT-SW***, ***SERVER-SW***, ***DMZ-SW*** |
| Wireless LAN controller | Cisco WLC-2504 | 1 | ***Cisco-Wireless-LAN-Controller*** |
| Lightweight access points | LAP-PT | 5 | One per department switch |
| Voice gateway | Cisco 2811 | 1 | ***Cisco-Voice-Gateway*** |
| IP phones | Cisco 7960 | 10 | Two per department |
| Servers | Server-PT | 8 | 3 inside (***DHCP***, ***DNS***, ***RADIUS***) · 5 in the DMZ (***FTP***, ***Web***, ***Email***, ***App***, ***NAS***) |
| End devices | PC, printer, laptop, tablet, smartphone | 5 sets | One set per department |
| Simulated Internet | Cloud router + 2 remote clients | 1 | ***INTERNET/CLOUD*** |

---

## Requirements Coverage

---

## Addressing Plan

### VLANs and subnets

| VLAN | Name | Subnet | Used for | Gateway | Active gateway |
|---|---|---|---|---|---|
| `10` | ***MGT*** | `192.168.10.0/24` | Network administration | `HSRP VIP 192.168.10.1` | CORE-SW1 |
| `20` | ***LAN*** | `172.16.0.0/16` | Wired PCs and printers | `HSRP VIP 172.16.0.1` | CORE-SW1 |
| `50` | ***WLAN*** | `10.20.0.0/16` | Wireless clients, LAPs, WLC | `HSRP VIP 10.20.0.1` | CORE-SW2 |
| `70` | ***VOIP*** | `172.30.0.0/16` | IP phones (voice VLAN) | `Voice gateway 172.30.0.1` | n/a |
| `90` | ***INSIDE-SERVERS*** | `10.11.11.32/27` | DHCP / AD, DNS, RADIUS | `HSRP VIP 10.11.11.33` | CORE-SW2 |
| `199` | ***BLACKHOLE*** | none | Unused access ports (shut down) | none | n/a |
| none (routed) | ***DMZ*** | `10.11.11.0/27` | FTP, Web, Email, App, NAS | ASA `10.11.11.1` | n/a |

### Transit links

| Link | Subnet |
|---|---|
| **CORE-SW1 ⇄ PERIMETER-FW1** | `10.2.2.0/30` |
| **CORE-SW1 ⇄ PERIMETER-FW2** | `10.2.2.4/30` |
| **CORE-SW2 ⇄ PERIMETER-FW1** | `10.2.2.8/30` |
| **CORE-SW2 ⇄ PERIMETER-FW2** | `10.2.2.12/30` |
| **PERIMETER-FW1 ⇄ Jio ISP** | `105.100.50.0/30` |
| **PERIMETER-FW2 ⇄ Jio ISP** | `105.100.50.4/30` |
| **PERIMETER-FW1 ⇄ Airtel ISP** | `197.200.100.0/30` |
| **PERIMETER-FW2 ⇄ Airtel ISP** | `197.200.100.4/30` |
| **DMZ (Server Farm)** | `10.11.11.0/27` |
| **Jio ISP ⇄ Internet** | `20.20.20.0/30` |
| **Airtel ISP ⇄ Internet** | `30.30.30.0/30` |
| **Remote Internet users** | `8.0.0.0/8` (`8.0.0.10` and `8.0.0.20`) |

> **Convention:** on each /30, the ISP router or core switch takes the first usable address and the firewall takes the second. On the DMZ /27 the firewall takes the first usable address (.1) because it is the servers' gateway.

---

## Implementation

The network was built in eleven steps. Configuration is collapsed under each step; angle-bracket values are placeholders for lab credentials.

### Step 1: Build the topology

- Placed devices top-down (ISPs → firewalls → core → access → hosts) and cabled them with a **consistent port plan**, so one tested template configures every access switch.
- Named every device, colour-coded the floors and zones, and annotated each segment with its VLANs and subnet.
- Swapped the laptops' Ethernet module for a wireless one and powered the IP phones and lightweight APs.
- Grouped the simulated Internet (cloud router and two remote clients) into a cluster to keep the diagram readable.

### Step 2: Baseline hardening, SSH and management ACL

Applied to every switch from a single text template, changing only the hostname.

- Hostname, console password with `login`, `logging synchronous` and a 3-minute `exec-timeout`
- Enable password, MOTD warning banner, `no ip domain-lookup`, `service password-encryption`
- SSH v2 with a local user and 1024-bit RSA keys; the VTY lines accept SSH only (Telnet disabled)
- Standard ACL 1 permits only the management network 192.168.10.0/24 and is applied to the VTY lines with `access-class`

<details>
<summary><b>Show configuration</b></summary>

```
hostname SALES-SW
no ip domain-lookup
service password-encryption
enable password <enable-password>
banner motd #No unauthorized access#
!
line console 0
 password <console-password>
 login
 logging synchronous
 exec-timeout 3 0
!
username <admin-user> password <admin-password>
ip domain-name <domain-name>
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
!
access-list 1 permit 192.168.10.0 0.0.0.255
access-list 1 deny any
!
line vty 0 15
 login local
 transport input ssh
 access-class 1 in
```

</details>

### Step 3: VLANs, trunks and port roles

- **Access switches:** Fa0/1–2 are trunks to the two cores; VLANs 10 / 20 / 50 / 70 / 199 are created; ports follow the standard map below; every unused port is parked in VLAN 199 and shut down.
- **Core switches:** Gi1/0/3–8 are trunks to the six access switches; VLANs 10 / 20 / 50 / 70 / 90 are created. No black-hole VLAN is needed on the core because no user ports exist there.
- **Management VLAN 10** is intended for the network administrators in ICT; no other department's ports are placed in it.
- **IP phones** use `switchport voice vlan 70` rather than an access VLAN, so voice and data share one cable but stay separate.

Standard access-switch port map (identical on every department switch):

| Ports | Role | VLAN |
|---|---|---|
| Fa0/1 – Fa0/2 | 802.1Q trunks to CORE-SW1 and CORE-SW2 | all |
| Fa0/3 – Fa0/4 | PC and printer | 20 (LAN) |
| Fa0/5 – Fa0/6 | IP phones | voice 70 (VOIP) |
| Fa0/7 | Lightweight AP | 50 (WLAN) |
| Fa0/8 – Fa0/24, Gi0/1 – Gi0/2 | Unused, administratively down | 199 (BLACKHOLE) |

SERVER-SW port map:

| Ports | Role | VLAN |
|---|---|---|
| Fa0/1 – Fa0/2 | 802.1Q trunks to the cores | all |
| Fa0/3 – Fa0/5 | DHCP, DNS and RADIUS servers | 90 (INSIDE-SERVERS) |
| Fa0/6 | Wireless LAN controller (same VLAN as the APs) | 50 (WLAN) |
| Fa0/7 | Voice gateway (trunk) | 70 tagged |

The DMZ switch is a plain Layer-2 switch with no VLANs and a single uplink to PERIMETER-FW1.

<details>
<summary><b>Show configuration</b></summary>

Access switch:

```
interface range FastEthernet0/1 - 2
 switchport mode trunk
!
vlan 10
 name MGT
vlan 20
 name LAN
vlan 50
 name WLAN
vlan 70
 name VOIP
vlan 199
 name BLACKHOLE
!
interface range FastEthernet0/3 - 4
 switchport mode access
 switchport access vlan 20
interface range FastEthernet0/5 - 6
 switchport mode access
 switchport voice vlan 70
interface FastEthernet0/7
 switchport mode access
 switchport access vlan 50
interface range FastEthernet0/8 - 24 , GigabitEthernet0/1 - 2
 switchport mode access
 switchport access vlan 199
 shutdown
```

Core switch:

```
vlan 10
 name MGT
vlan 20
 name LAN
vlan 50
 name WLAN
vlan 70
 name VOIP
vlan 90
 name INSIDE-SERVERS
!
interface range GigabitEthernet1/0/3 - 8
 switchport mode trunk
```

</details>

### Step 4: Spanning-tree protection

PortFast and BPDU Guard are enabled on **access ports only**, never on trunks. Hosts go straight to forwarding instead of waiting 20–30 seconds, and a rogue switch plugged into a user port is shut down. On SERVER-SW the trunk port Fa0/7 is skipped; on DMZ-SW every port is an access port.

<details>
<summary><b>Show configuration</b></summary>

```
interface range FastEthernet0/3 - 24
 spanning-tree portfast
 spanning-tree bpduguard enable
```

</details>

### Step 5: LACP EtherChannel between the cores

Three physical links between CORE-SW1 and CORE-SW2 (Gi1/0/9–11) are bundled into Port-channel 1 using LACP (active on one side, passive on the other) and run as a trunk. The group number matches on both switches.

<details>
<summary><b>Show configuration</b></summary>

```
! CORE-SW1
interface range GigabitEthernet1/0/9 - 11
 channel-group 1 mode active
interface Port-channel1
 switchport mode trunk
!
! CORE-SW2: identical, but with "channel-group 1 mode passive"
```

</details>

### Step 6: Layer-3 core, HSRP load sharing and DHCP relay

- `ip routing` turns each 3650 into a router; the uplinks to the firewalls are routed ports (`no switchport`).
- Every VLAN gets an SVI on both cores and its **own HSRP group** (group number = VLAN ID). The switch whose SVI has the higher address becomes active, so **CORE-SW1 is active for VLANs 10 and 20 and CORE-SW2 for VLANs 50 and 90**. Both cores forward traffic, and either one can carry everything if the other fails.
- SVIs on VLANs 10, 20 and 50 relay DHCP requests to the central server with `ip helper-address`. VLAN 90 needs no relay because its servers are static. VLAN 70 has no SVI; the voice gateway routes it (Step 11).

| VLAN | HSRP virtual IP | CORE-SW1 SVI | CORE-SW2 SVI |
|---|---|---|---|
| 10 | 192.168.10.1 | 192.168.10.3 | 192.168.10.2 |
| 20 | 172.16.0.1 | 172.16.0.3 | 172.16.0.2 |
| 50 | 10.20.0.1 | 10.20.0.2 | 10.20.0.3 |
| 90 | 10.11.11.33 | 10.11.11.34 | 10.11.11.35 |

<details>
<summary><b>Show configuration (CORE-SW1)</b></summary>

```
ip routing
!
interface GigabitEthernet1/1/1
 no switchport
 ip address 10.2.2.1 255.255.255.252
interface GigabitEthernet1/1/2
 no switchport
 ip address 10.2.2.5 255.255.255.252
!
interface Vlan10
 ip address 192.168.10.3 255.255.255.0
 standby 10 ip 192.168.10.1
 ip helper-address 10.11.11.36
 no shutdown
interface Vlan20
 ip address 172.16.0.3 255.255.0.0
 standby 20 ip 172.16.0.1
 ip helper-address 10.11.11.36
 no shutdown
interface Vlan50
 ip address 10.20.0.2 255.255.0.0
 standby 50 ip 10.20.0.1
 ip helper-address 10.11.11.36
 no shutdown
interface Vlan90
 ip address 10.11.11.34 255.255.255.224
 standby 90 ip 10.11.11.33
 no shutdown
```

CORE-SW2 mirrors this with the addresses from the table above and uplinks 10.2.2.9 and 10.2.2.13.

</details>

### Step 7: DHCP pools and static addressing

The central DHCP server in the inside zone (VLAN 90) serves three pools. All servers, inside and DMZ, use static addresses.

| Pool | Network | Default gateway | DNS | Notes |
|---|---|---|---|---|
| MGT | 192.168.10.0/24 | 192.168.10.1 | 10.11.11.37 | Network administrators |
| LAN | 172.16.0.0/16 | 172.16.0.1 | 10.11.11.37 | Sized for 1,000 hosts |
| WLAN | 10.20.0.0/16 | 10.20.0.1 | 10.11.11.37 | WLC address 10.20.0.10 so the APs can find the controller |
| VOIP | 172.30.0.0/16 | 172.30.0.1 | n/a | Served by the voice gateway with option 150 |

| Inside server | Address |
|---|---|
| DHCP (acts as the Active Directory server) | 10.11.11.36 |
| DNS | 10.11.11.37 |
| RADIUS | 10.11.11.38 |

### Step 8: OSPF

- Process 35, area 0, on both cores, both firewalls, both ISP routers and the cloud router.
- Every router has a **unique router ID**; duplicates stop neighbours from forming.
- Each core advertises its four SVI subnets plus its two firewall-facing /30s. The ASAs advertise their directly connected networks (ASA `network` statements take a full subnet mask, not a wildcard).
- OSPF was chosen over EIGRP (Cisco-proprietary) and RIP (slower and less scalable).

<details>
<summary><b>Show configuration (CORE-SW1)</b></summary>

```
router ospf 35
 router-id 1.1.1.1
 network 10.2.2.0 0.0.0.3 area 0
 network 10.2.2.4 0.0.0.3 area 0
 network 192.168.10.0 0.0.0.255 area 0
 network 172.16.0.0 0.0.255.255 area 0
 network 10.20.0.0 0.0.255.255 area 0
 network 10.11.11.32 0.0.0.31 area 0
```

</details>

---

## ⚙️ Fundamental Device Configuration
Configured baseline administrative and security settings across all network devices, including:
- Unique hostnames to switches and networking devices
- Console access passwords
- MOTD (Message of the Day) banner warnings
- Executive session timeout for inactive management sessions
- Enabled logging synchronous for improved CLI usability
- Disabled automatic DNS resolution on switches to improve CLI response time and prevent unnecessary DNS lookups
---
## 🔐 Secure Remote Management
Implemented secure remote administration features by configuring SSH-based access for secure device management. Additionally, a standard Access Control List (ACL) was implemented to restrict administrative access, ensuring that only devices within the dedicated management VLAN/network are authorized to perform remote management operations.

---
## 🌐 VLAN & Switching Configuration
Configured Layer 2 and Layer 3 switching infrastructure. Established trunk links between switches, configured VLAN assignments and assigned access ports to appropriate VLANs based on connected devices and departments.

## EtherChannel & Link Aggregation

* **Link Bundling (LACP)**: Configured LACP (IEEE 802.3ad) across interfaces `Gig1/0/9 - 11` on both Multi-Layer Switches (`MLSW1` & `MLSW2`) to aggregate bandwidth, establish redundancy and create logical link `Port-Channel 1` (`Po1`).
* **Load-Balancing Algorithm**: Set frame distribution to `src-mac` (Source MAC address hashing) to balance outbound traffic streams across the physical member links based on the originating device's hardware address.
* **Spanning Tree Protocol (STP) Behavior**: STP treats the bundled ports as a single logical link (`Po1`), preventing Layer 2 loops while allowing standard blocking (`Altn BLK`) and forwarding (`Desg FWD`) roles on the aggregate interface.
* **Verification Commands**:
  ```cisconetwork
  Switch# show etherchannel summary
  Switch# show etherchannel load-balance
  ```


---

* **Verification of Subnetting :** 
```cisconetwork 
Switch# show ip interface brief 
``` 

> ### 💡 What i learned about subnetting for point-to-point Links
> 
> * **Standard Approach (`/30`)**: Point-to-point connections only require 2 usable host IP addresses. Traditionally, a `/30` subnet is assigned (4 total IP addresses: 1 network ID, 2 usable host IPs, and 1 broadcast address).
> * **Optimized Approach (`/31`)**: Defined by **RFC 3021**, `/31` subnets drop the requirement for separate network and broadcast addresses on point-to-point links. Both available IP addresses are used as valid host addresses, cutting IP waste by 50%.
> * **Note**: Cisco packet tracer do not support RFC 3021 so i stick with /30 for point-to-point links.

---

## First Hop Redundancy Protocol (HSRP) & Gateway Load Sharing
![alt text](/img/image.png)
To eliminate single points of failure at the default gateway level, Hot Standby Router Protocol (HSRP) is configured across `CORE-SW1` and `CORE-SW2`. An **Active/Active gateway load-sharing** strategy is implemented to distribute traffic processing across both distribution switches rather than leaving hardware idle.

* **Deterministic Failover**: Gateways role are explicitly assigned using HSRP priorities so that it can be configured easily without having to rely on the default IP address for failover. 
Primary switches automatically reclaim the Active gateway role upon recovering from a failure.
* **Gateway Distribution Matrix**:
  * **CORE-SW1 (Primary Gateway)**: Active for **VLAN 10** (Management) and **VLAN 20** (LAN). Standby for VLANs 50 and 90.
  * **CORE-SW2 (Primary Gateway)**: Active for **VLAN 50** (WLAN) and **VLAN 90** (VOIP). Standby for VLANs 10 and 20.

* **Verification of Hop Redundancy**
```cisconetwork 
show standby brief
```

---
