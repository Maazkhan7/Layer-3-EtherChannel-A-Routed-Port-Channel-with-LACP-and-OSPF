<div align="center">

# 🌐 Layer 3 EtherChannel — A Routed Port-Channel with LACP and OSPF

### Cisco Packet Tracer · Switching Series · `no switchport`, IP on a Port-Channel, Multilayer Switch Routing

![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Layer](https://img.shields.io/badge/EtherChannel-Layer%203-orange?style=for-the-badge)
![Protocol](https://img.shields.io/badge/Bundle-LACP%20(802.3ad)-blueviolet?style=for-the-badge)
![Routing](https://img.shields.io/badge/Routing-OSPF%20Area%200-success?style=for-the-badge)
![Bandwidth](https://img.shields.io/badge/Bundle%20BW-400%20Mbps-yellow?style=for-the-badge)
![Switches](https://img.shields.io/badge/Switches-2%20x%20Catalyst%203560--24PS-informational?style=for-the-badge)
![Status](https://img.shields.io/badge/Lab-Completed%20%E2%9C%85-brightgreen?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-CCNA%20%2F%20CCNP%20SWITCH-darkred?style=for-the-badge)

**In the previous two labs the port-channel was a Layer 2 trunk.**
This time the four links become **one routed interface** with its own IP address, and the two multilayer switches exchange routes over it with OSPF. No VLANs, no trunk, no STP on the bundle.

</div>

---

## 📑 Table of Contents

1. [Lab Objective](#-lab-objective)
2. [Topology](#-topology)
3. [Addressing](#-addressing)
4. [Layer 2 vs Layer 3 EtherChannel](#-layer-2-vs-layer-3-etherchannel)
5. [Configuration](#-configuration)
6. [Verification Stage by Stage](#-verification-stage-by-stage)
7. [How the Packets Travel](#-how-the-packets-travel)
8. [Commands Reference](#-commands-reference)
9. [Troubleshooting Guide](#-troubleshooting-guide)
10. [Key Takeaways](#-key-takeaways)
11. [Next Labs](#-next-labs)
12. [Author](#-author)

---

## 🎯 Lab Objective

| # | Question | Evidence |
|---|----------|----------|
| 1 | Did LACP bundle all four routed ports? | `show etherchannel`, `show etherchannel summary` |
| 2 | Is the bundle really **Layer 3**? | Group state `L3`, flags `RU` |
| 3 | Does the port-channel carry an IP address while the members carry none? | `show interfaces port-channel 1`, `show ip interface brief` |
| 4 | Do the switches exchange routes across the bundle? | `show ip route` on S-1 and S-2 |
| 5 | Can hosts in both VLANs reach the far side? | `ping` tests from PC0 and PC2 |

---

## 🗺️ Topology

```text
                                                              ┌──────────────────────┐
                                                              │  VLAN 10 (CISCO)     │
                                                              │  10.1.1.0/24         │
                                                              │  PC0        PC1      │
                                                              └─────────┬────────────┘
                                                                        │ Fa0/1-10
 ┌───────────────────┐   ══ Fa0/21 ══════════════ Fa0/21 ══   ┌─────────┴──────────┐
 │       S-1         │   ══ Fa0/22 ══════════════ Fa0/22 ══   │        S-2         │
 │   3560-24PS       │   ══ Fa0/23 ══════════════ Fa0/23 ══   │    3560-24PS       │
 │  LACP PASSIVE     │   ══ Fa0/24 ══════════════ Fa0/24 ══   │   LACP ACTIVE      │
 │                   │        Layer 3 Port-channel 1          │  Vlan10 10.1.1.1   │
 │ Po1  1.1.1.1/24   │──────── 1.1.1.0/24 · OSPF area 0 ──────│  Vlan20 20.1.1.1   │
 │ Lo1  200.100.100.1│                                        │ Po1  1.1.1.2/24    │
 └───────────────────┘                                        └─────────┬──────────┘
                                                                        │ Fa0/11-20
                                                              ┌─────────┴────────────┐
                                                              │  VLAN 20 (MS)        │
                                                              │  20.1.1.0/24         │
                                                              │  PC2        PC3      │
                                                              └──────────────────────┘
```

> 📸 `![Topology](images/00-topology.png)`

---

## 📋 Addressing

| Device | Interface | IP Address | Notes |
|--------|-----------|------------|-------|
| **S-1** | Port-channel 1 | `1.1.1.1/24` | Routed port-channel (Fa0/21-24 are members) |
| **S-1** | Loopback 1 | `200.100.100.1/32` | Test target, advertised in OSPF |
| **S-2** | Port-channel 1 | `1.1.1.2/24` | Routed port-channel (Fa0/21-24 are members) |
| **S-2** | Vlan 10 (SVI) | `10.1.1.1/24` | Gateway for PC0 and PC1 |
| **S-2** | Vlan 20 (SVI) | `20.1.1.1/24` | Gateway for PC2 and PC3 |

| VLAN | Name | Subnet | Hosts | Ports on S-2 |
|:----:|------|--------|-------|:------------:|
| 10 | `CISCO` | 10.1.1.0/24 | PC0, PC1 | Fa0/1-10 |
| 20 | `MS` | 20.1.1.0/24 | PC2, PC3 | Fa0/11-20 |

| Device | LACP mode |
|--------|:---------:|
| S-1 | **passive** |
| S-2 | **active** |

---

## 🔀 Layer 2 vs Layer 3 EtherChannel

| | **Layer 2 EtherChannel** (previous labs) | **Layer 3 EtherChannel** (this lab) |
|---|:---:|:---:|
| Member ports | `switchport` (default) | **`no switchport`** (routed) |
| What sits on the port-channel | Trunk or access settings, VLANs | **An IP address** |
| Carries VLANs | ✅ yes (802.1Q trunk) | ❌ no, a routed point-to-point link |
| `show etherchannel` group state | `L2` | **`L3`** |
| `show etherchannel summary` flags | **SU** | **RU** |
| Max ports / port-channels shown | 8 / 1 | 16 / 16 |
| Spanning Tree on the bundle | Treated as one link | Not used on a routed link on real hardware |
| Typical use | Switch-to-switch access and distribution links | Distribution-to-core links between multilayer switches |
| Needs | Trunk settings matching on both ends | An IP subnet and a routing protocol (or static routes) |

---

## ⚙️ Configuration

### S-1 (LACP passive, OSPF)

```bash
Switch(config)# hostname S-1

S-1(config)# interface range fastEthernet 0/21-24
S-1(config-if-range)# no switchport
S-1(config-if-range)# channel-group 1 mode passive

S-1(config)# interface port-channel 1
S-1(config-if)# ip address 1.1.1.1 255.255.255.0

S-1(config)# interface loopback 1
S-1(config-if)# ip address 200.100.100.1 255.255.255.255

S-1(config)# ip routing
S-1(config)# router ospf 1
S-1(config-router)# network 200.100.100.1 0.0.0.0 area 0
S-1(config-router)# network 1.1.1.0 0.0.0.255 area 0
```

### S-2 (LACP active, VLANs, SVIs, OSPF)

```bash
Switch(config)# hostname S-2

S-2(config)# vlan 10
S-2(config-vlan)# name CISCO
S-2(config)# vlan 20
S-2(config-vlan)# name MS

S-2(config)# interface range fastEthernet 0/1-10
S-2(config-if-range)# switchport mode access
S-2(config-if-range)# switchport access vlan 10

S-2(config)# interface range fastEthernet 0/11-20
S-2(config-if-range)# switchport mode access
S-2(config-if-range)# switchport access vlan 20

S-2(config)# interface vlan 10
S-2(config-if)# ip address 10.1.1.1 255.255.255.0
S-2(config)# interface vlan 20
S-2(config-if)# ip address 20.1.1.1 255.255.255.0

S-2(config)# interface range fastEthernet 0/21-24
S-2(config-if-range)# no switchport
S-2(config-if-range)# channel-group 1 mode active

S-2(config)# interface port-channel 1
S-2(config-if)# ip address 1.1.1.2 255.255.255.0

S-2(config)# ip routing
S-2(config)# router ospf 1
S-2(config-router)# network 10.1.1.0 0.0.0.255 area 0
S-2(config-router)# network 20.1.1.0 0.0.0.255 area 0
S-2(config-router)# network 1.1.1.0 0.0.0.255 area 0
```

> ℹ️ **About the `network` statements.** The lab diagram uses `network 1.0.0.0 0.0.0.255` (and `10.1.1.0 0.255.255.255` on S-2). Packet Tracer formed the OSPF adjacency with them, but the precise form above matches each interface's own subnet and is the safer choice on real devices.

**Order matters for a Layer 3 bundle**

1. `no switchport` on the member ports **first**, so they become routed ports.
2. Then `channel-group 1 mode ...`. The port-channel is created as a **Layer 3** interface.
3. Put the IP address on the **port-channel**, never on the member ports.
4. Turn on `ip routing`, because a multilayer switch routes only when you enable it.

---

## 🔍 Verification Stage by Stage

### ✅ Stage 1 — LACP Negotiation on Both Switches

```text
S-1# show etherchannel port-channel
Port-channel: Po1    (Primary Aggregator)
Age of the Port-channel   = 00d:00h:07m:32s
Logical slot/port   = 2/1       Number of ports = 4
HotStandBy port = null
Port state          = Port-channel
Protocol            =   LACP

Index   Load   Port     EC state        No of bits
  0     00     Fa0/24   Passive            0
  0     00     Fa0/22   Passive            0
  0     00     Fa0/21   Passive            0
  0     00     Fa0/23   Passive            0
```

```text
S-2# show etherchannel port-channel
Port-channel: Po1    (Primary Aggregator)
Age of the Port-channel   = 00d:00h:11m:48s
Logical slot/port   = 2/1       Number of ports = 4
Protocol            =   LACP

Index   Load   Port     EC state        No of bits
  0     00     Fa0/23   Active             0
  0     00     Fa0/22   Active             0
  0     00     Fa0/21   Active             0
  0     00     Fa0/24   Active             0
```

| Switch | EC state | Role in the negotiation |
|:------:|:--------:|-------------------------|
| S-1 | **Passive** | Waits for LACP packets and answers |
| S-2 | **Active** | Starts the LACP negotiation |

✅ Protocol **LACP**, four ports, no hot-standby port. Active + passive forms the bundle.

> 📸 `![Stage 1a](images/01-s1-port-channel.png)` `![Stage 1b](images/08-s2-port-channel.png)`

---

### ✅ Stage 2 — The Bundle Is Layer 3 (`L3` and `RU`)

```text
S-1# show etherchannel                              S-2# show etherchannel
Group: 1                                            Group: 1
Group state = L3                                    Group state = L3
Ports: 4   Maxports = 16                            Ports: 4   Maxports = 16
Port-channels: 1 Max Port-channels = 16             Port-channels: 1 Max Port-channels = 16
Protocol:   LACP                                    Protocol:   LACP

S-1# show etherchannel summary                      S-2# show etherchannel summary
Group  Port-channel  Protocol    Ports              Group  Port-channel  Protocol    Ports
1      Po1(RU)       LACP   Fa0/21(P) Fa0/22(P)     1      Po1(RU)       LACP   Fa0/21(P) Fa0/22(P)
                            Fa0/23(P) Fa0/24(P)                                 Fa0/23(P) Fa0/24(P)
```

| Item | Value | Meaning |
|------|:-----:|---------|
| Group state | **L3** | A routed EtherChannel (it was `L2` in the previous labs) |
| Flags | **R** | **L**ayer **3** (the previous labs showed `S`) |
| Flags | **U** | In use |
| Member ports | **(P)** x4 | All four ports are bundled |

✅ `Po1(RU)` with four `(P)` ports on both switches is the healthy Layer 3 result.

> 📸 `![Stage 2a](images/02-s1-etherchannel-summary.png)` `![Stage 2b](images/07-s2-etherchannel-summary.png)`

---

### ✅ Stage 3 — The Port-Channel Interface Itself (S-1)

```text
S-1# show interfaces port-channel 1
Port-channel1 is up, line protocol is up (connected)
  Hardware is EtherChannel, address is 0005.5e40.04c6
  Internet address is 1.1.1.1/24
  MTU 1500 bytes, BW 400000 Kbit, DLY 100 usec,
     reliability 255/255, txload 1/255, rxload 1/255
  Encapsulation ARPA, loopback not set
  Full-duplex, 100Mb/s
  Members in this channel: Fa0/24 Fa0/22 Fa0/21 Fa0/23
  ARP type: ARPA, ARP Timeout 04:00:00
  956 packets input, 193351 bytes
  2357 packets output, 263570 bytes
  0 input errors, 0 CRC, 0 output errors, 0 collisions
```

| Field | Value | Meaning |
|-------|-------|---------|
| Status | **up / up** | The logical interface works |
| **Internet address** | **1.1.1.1/24** | The IP lives on the **port-channel** |
| **BW** | **400000 Kbit** | 4 x 100 Mbps: the bundle bandwidth the routing protocol sees |
| Members | Fa0/21, 22, 23, 24 | The physical links inside the bundle |
| Errors | 0 | Clean links |

> 📸 `![Stage 3](images/03-s1-interface-po1.png)`

---

### ✅ Stage 4 — Members Carry No IP, the Port-Channel and Loopback Do

```text
S-1# show ip interface brief
Interface          IP-Address      OK? Method Status                Protocol
Port-channel1      1.1.1.1         YES manual up                    up
FastEthernet0/1    unassigned      YES unset  down                  down
   ... (Fa0/2 to Fa0/20: unassigned, down)
FastEthernet0/21   unassigned      YES unset  up                    up
FastEthernet0/22   unassigned      YES unset  up                    up
FastEthernet0/23   unassigned      YES unset  up                    up
FastEthernet0/24   unassigned      YES unset  up                    up
GigabitEthernet0/1 unassigned      YES unset  down                  down
GigabitEthernet0/2 unassigned      YES unset  down                  down
Loopback1          200.100.100.1   YES manual up                    up
Vlan1              unassigned      YES unset  administratively down down
```

✅ **Fa0/21 to Fa0/24 are up/up with no IP address.** Only `Port-channel1` (1.1.1.1) and `Loopback1` (200.100.100.1) have addresses, exactly the Layer 3 design.

> 📸 `![Stage 4](images/04-s1-ip-interface-brief.png)`

---

### ✅ Stage 5 — Routes Learned Across the Bundle

```text
S-1# show ip route
     1.0.0.0/24 is subnetted, 1 subnets
C       1.1.1.0 is directly connected, Port-channel1
     10.0.0.0/24 is subnetted, 1 subnets
O       10.1.1.0 [110/2] via 1.1.1.2, 00:06:33, Port-channel1
     20.0.0.0/24 is subnetted, 1 subnets
O       20.1.1.0 [110/2] via 1.1.1.2, 00:06:23, Port-channel1
     200.100.100.0/32 is subnetted, 1 subnets
C       200.100.100.1 is directly connected, Loopback1
```

```text
S-2# show ip route
     1.0.0.0/24 is subnetted, 1 subnets
C       1.1.1.0 is directly connected, Port-channel1
     10.0.0.0/24 is subnetted, 1 subnets
C       10.1.1.0 is directly connected, Vlan10
     20.0.0.0/24 is subnetted, 1 subnets
C       20.1.1.0 is directly connected, Vlan20
     200.100.100.0/32 is subnetted, 1 subnets
O       200.100.100.1 [110/2] via 1.1.1.1, 00:07:23, Port-channel1
```

| Switch | Learned by OSPF (`O`) | Next hop | Out interface |
|:------:|-----------------------|:--------:|:-------------:|
| S-1 | 10.1.1.0/24 and 20.1.1.0/24 | 1.1.1.2 (S-2) | Port-channel1 |
| S-2 | 200.100.100.1/32 | 1.1.1.1 (S-1) | Port-channel1 |

- `[110/2]` is administrative distance **110** (OSPF) with metric **2**.
- The next hop is the **port-channel address**, so the four cables behave like one routed link.

> 📸 `![Stage 5a](images/06-s1-ip-route.png)` `![Stage 5b](images/09-s2-ip-route.png)`

---

### ✅ Stage 6 — VLANs on S-2

```text
S-2# show vlan
VLAN Name       Status    Ports
1    default    active    Gig0/1, Gig0/2
10   CISCO      active    Fa0/1 - Fa0/10
20   MS         active    Fa0/11 - Fa0/20
1002-1005       default VLANs
```

✅ The two access VLANs live on S-2 only. The bundle itself carries **no VLANs**, only routed IP traffic.

> 📸 `![Stage 6](images/10-s2-vlan.png)`

---

### ✅ Stage 7 — End-to-End Connectivity

```text
PC2> ping 200.100.100.1                  (VLAN 20 host → S-1 loopback)
Reply from 200.100.100.1: bytes=32 time<1ms TTL=254   (x4)
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)

PC0> ping 200.100.100.1                  (VLAN 10 host → S-1 loopback)
Reply from 200.100.100.1: bytes=32 time<1ms TTL=254   (x4)
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)

PC2> ping 10.1.1.3                       (VLAN 20 host → VLAN 10 host)
Request timed out.
Reply from 10.1.1.3: bytes=32 time<1ms TTL=127   (x3)
Packets: Sent = 4, Received = 3, Lost = 1 (25% loss)
```

| Test | Result | TTL | What it proves |
|------|:------:|:---:|----------------|
| PC2 → S-1 loopback | 0% loss | 254 | VLAN 20 reaches S-1 across the routed bundle |
| PC0 → S-1 loopback | 0% loss | 254 | VLAN 10 reaches S-1 across the routed bundle |
| PC2 → PC0/PC1 range | 3 of 4 replies | 127 | S-2 routes between VLAN 20 and VLAN 10 |

**Reading the TTL values**

- **254:** the reply starts at 255 on the Cisco switch and loses 1 when S-2 routes it back to the PC.
- **127:** a PC starts at 128 and loses 1 at the routing hop (S-2's SVI).
- The **first packet of the last test is lost** because of the ARP request for the first contact. The following packets succeed.

> 📸 `![Stage 7a](images/11-ping-pc2-loopback.png)` `![Stage 7b](images/12-ping-pc2-vlan10.png)` `![Stage 7c](images/13-ping-pc0-loopback.png)`

---

## 🧭 How the Packets Travel

```text
 PC2 (VLAN 20)                                                    S-1 Loopback1
 20.1.1.x ──▶ [ S-2 SVI Vlan20 20.1.1.1 ] ══ Po1 (4 x LACP links) ══▶ 200.100.100.1
              routing decision: OSPF route          1.1.1.2 ──▶ 1.1.1.1
              next hop 1.1.1.1 out Po1
```

1. PC2 sends the packet to its gateway, the S-2 SVI `20.1.1.1`.
2. S-2 finds `200.100.100.1` in its routing table (learned by OSPF) with next hop `1.1.1.1` out `Port-channel1`.
3. The port-channel hashes the flow onto **one** of the four member links and delivers it to S-1.
4. S-1 owns `200.100.100.1` (Loopback1) and replies the same way.

---

## 🛠️ Commands Reference

```bash
! ---- Build a Layer 3 EtherChannel ----
interface range fastEthernet 0/21-24
 no switchport
 channel-group 1 mode active          ! or: passive
interface port-channel 1
 ip address 1.1.1.2 255.255.255.0
ip routing
router ospf 1
 network 1.1.1.0 0.0.0.255 area 0

! ---- Verify ----
show etherchannel                       ! Group state = L3
show etherchannel summary               ! Po1(RU), ports (P)
show etherchannel port-channel
show interfaces port-channel 1
show ip interface brief
show ip route
show ip ospf neighbor
show etherchannel load-balance
```

---

## 🧯 Troubleshooting Guide

| Symptom | Likely cause | Check |
|---------|--------------|-------|
| Summary shows `SU` instead of `RU` | Members were left as switch ports, so the bundle is Layer 2 | `no switchport` on the members, then rebuild the channel-group |
| Ports show `(s)` suspended or `(I)` | Members differ (switchport vs routed, speed, duplex) or the far end is not configured | `show etherchannel detail` |
| Both ends `passive` | Nobody starts LACP | Set one side to `active` |
| Port-channel up, no OSPF routes | `ip routing` missing, or `network` statement does not cover the subnet | `show ip ospf neighbor`, `show ip protocols` |
| Hosts cannot reach the gateway | SVI down (no active port in the VLAN) or hosts in the wrong VLAN | `show ip interface brief`, `show vlan` |
| IP address rejected on a member port | The port is part of a channel-group | Configure the IP on the **port-channel** instead |

---

## 🎓 Key Takeaways

1. 🌐 **A Layer 3 EtherChannel is a routed link.** The members use `no switchport` and the IP address goes on the port-channel.
2. 🧱 **The order matters:** `no switchport` first, then `channel-group`, then the IP on the port-channel.
3. 🔎 **Check the labels:** group state `L3` and flags `RU` instead of `L2` and `SU`.
4. 🚫 **No VLANs and no trunk on the bundle.** It is a point-to-point routed link, so there is nothing to allow or tag.
5. 📶 **The bundle reports 400000 Kbit** (4 x 100 Mbps), which is the bandwidth routing protocols use for the link.
6. 🧭 **OSPF runs over Po1** like over any routed interface, and the next hop is the port-channel address.
7. 🔀 **Multilayer switches route VLANs too:** S-2 routes between VLAN 10 and VLAN 20 with SVIs (TTL 127) and toward S-1 across Po1.
8. 🤝 **LACP still decides who bundles.** active + passive forms the group, exactly as in the Layer 2 lab.

---


## 👨‍💻 Author

<div align="center">

**Maaz Khan**
CCNA-Certified Network and NOC Engineer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-maazkhanms-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/maazkhanms)
[![GitHub](https://img.shields.io/badge/GitHub-maazkhanms-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/maazkhanms)

⭐ If this lab helped you, give the repo a star!

`#CCNA` `#CCNP` `#EtherChannel` `#Layer3` `#LACP` `#OSPF` `#MultilayerSwitch` `#CiscoPacketTracer`

</div>
