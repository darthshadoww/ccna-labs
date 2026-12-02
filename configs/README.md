# Configs

Saved running-configurations and reusable CLI snippets per device.

**Naming convention:** `labXX-<device>.txt` or `dayXX-<device>.txt` — e.g. `lab01-ASA1.txt`, `day15-R1.txt`.

| File | Lab |
|------|-----|
| [day15-R1.txt](day15-R1.txt) | Day 15 VLSM — R1 interfaces + static routes |
| [day15-R2.txt](day15-R2.txt) | Day 15 VLSM — R2 interfaces + static routes |
| [day16-R1.txt](day16-R1.txt) | Day 16 VLANs — R1 one interface per VLAN |
| [day16-SW1.txt](day16-SW1.txt) | Day 16 VLANs — SW1 access VLANs + router uplinks |
| [day17-R1.txt](day17-R1.txt) | Day 17 VLANs — R1 router-on-a-stick |
| [day17-SW1.txt](day17-SW1.txt) | Day 17 VLANs — SW1 access + trunk to SW2 |
| [day17-SW2.txt](day17-SW2.txt) | Day 17 VLANs — SW2 trunks to SW1 and R1 |
| [day18-R1.txt](day18-R1.txt) | Day 18 MLS — R1 /30 to SW2 + Internet |
| [day18-SW2.txt](day18-SW2.txt) | Day 18 MLS — SW2 SVIs, routed port, default route |
| [day20-stp.txt](day20-stp.txt) | Day 20 STP — priorities + show commands |
| [day21-stp.txt](day21-stp.txt) | Day 21 STP — roots, cost, PortFast, BPDU Guard |
| [day22-rstp.txt](day22-rstp.txt) | Day 22 RSTP — Rapid PVST+, link-type shared / P2p |
| [day23-etherchannel.txt](day23-etherchannel.txt) | Day 23 EtherChannel — LACP, PAgP, L3 static, src-dst-ip |
| [day24-floating-static.txt](day24-floating-static.txt) | Day 24 floating statics — AD 111 via ISP |
| [day26-ospf.txt](day26-ospf.txt) | Day 26 OSPF Part 1 — area 0, loopbacks, default originate |
| [day27-ospf.txt](day27-ospf.txt) | Day 27 OSPF Part 2 — ip ospf 1 area 0, ref-bw, originate |
| [day28-ospf.txt](day28-ospf.txt) | Day 28 OSPF Part 3 — network type, timers, Type-5 default |
| [day29-hsrp.txt](day29-hsrp.txt) | Day 29 HSRPv2 — group 1, VIP .254, preempt |
| [day31-ipv6.txt](day31-ipv6.txt) | Day 31 IPv6 Part 1 — unicast-routing, three /64s |
| [day32-ipv6.txt](day32-ipv6.txt) | Day 32 IPv6 Part 2 — EUI-64, ipv6 enable, FE80 statics |
| [day34-standard-acls.txt](day34-standard-acls.txt) | Day 34 Standard ACLs — numbered R1, named R2 |
| [day35-extended-acls.txt](day35-extended-acls.txt) | Day 35 Extended ACLs — 101/102 proto + port |
| [day36-cdp-lldp.txt](day36-cdp-lldp.txt) | Day 36 CDP & LLDP — lldp transmit/receive |
| [day37-ntp.txt](day37-ntp.txt) | Day 37 NTP — server, MD5 key, update-calendar |
| [day39-dhcp.txt](day39-dhcp.txt) | Day 39 DHCP — pools, ip address dhcp, helper |
| [day40-snmp.txt](day40-snmp.txt) | Day 40 SNMP — Cisco1 ro / Cisco2 rw |
| [day41-syslog.txt](day41-syslog.txt) | Day 41 Syslog — timestamps, buffer 8192, host .100 |
| [day42-ssh.txt](day42-ssh.txt) | Day 42 SSH — RSA, transport input ssh, ACL 1 |

Grab a config from a device with:

```
enable
show running-config
```

...then paste it into a `.txt` file here. Handy for quick reference and for reviewers who don't want to open Packet Tracer.
