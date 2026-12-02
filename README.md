# CCNA — Labs, Configs & Notes

My hands-on journey toward the **Cisco Certified Network Associate (CCNA 200-301)** certification. This repo is a running portfolio of practice labs (Cisco Packet Tracer), device configurations, verification evidence, and study notes.

> **Status:** In progress 🚧 — labs and notes added as I complete them.

---

## 📁 Repo structure

```
ccna/
├── labs/          # One folder per lab: writeup + .pkt file + screenshots
│   ├── lab-01-asa-firewall/
│   ├── day-03-osi-model/
│   ├── day-04-passwords-encryption/
│   ├── day-06-mac-arp/
│   ├── day-08-router-config/
│   ├── day-09-interface-config/
│   ├── day-11-static-routing-part-1/
│   ├── day-11-2-troubleshooting-static-routes/
│   ├── day-12-life-of-a-packet/
│   ├── day-15-vlsm/
│   ├── day-16-vlans/
│   ├── day-17-vlans/
│   ├── day-18-multilayer-switching/
│   ├── day-20-analyzing-stp/
│   ├── day-21-configuring-stp/
│   ├── day-22-rapid-stp/
│   ├── day-23-etherchannel/
│   ├── day-24-floating-static/
│   ├── day-26-ospf-part-1/
│   ├── day-27-ospf-part-2/
│   ├── day-28-ospf-part-3/
│   ├── day-29-hsrp/
│   ├── day-31-ipv6-part-1/
│   ├── day-32-ipv6-part-2/
│   ├── day-34-standard-acls/
│   ├── day-35-extended-acls/
│   ├── day-36-cdp-lldp/
│   ├── day-37-ntp/
│   ├── day-39-dhcp/
│   ├── day-40-snmp/
│   ├── day-41-syslog/
│   └── day-42-ssh/
├── configs/       # Saved running-configs & key CLI snippets (.txt)
├── notes/         # Study notes, cheatsheets, exam-topic summaries
└── README.md
```

## 🧪 Labs index

| # | Lab | Topic | Evidence |
|---|-----|-------|----------|
| 01 | [ASA 5505 Firewall — Basic Settings & Firewall](labs/lab-01-asa-firewall/) | Security / ASA | ✅ writeup · ⬜ .pkt · ⬜ screenshot |
| 03 | [The OSI Model — Simulation Mode](labs/day-03-osi-model/) | OSI / protocol analysis | ✅ writeup · ⬜ .pkt · ⬜ screenshots |
| 04 | [Device Passwords & Encryption](labs/day-04-passwords-encryption/) | IOS hardening / passwords | ✅ writeup · ⬜ .pkt · ⬜ screenshots |
| 06 | [MAC Address Tables & ARP](labs/day-06-mac-arp/) | Switching / ARP | ✅ writeup · ⬜ .pkt · ⬜ screenshots |
| 08 | [Router Configuration — Connecting Networks](labs/day-08-router-config/) | Routing / IPv4 addressing | ✅ writeup · ⬜ .pkt · ⬜ screenshots |
| 09 | [Switch & Router Interface Configuration](labs/day-09-interface-config/) | Interfaces / speed-duplex / port security | ✅ writeup · ⬜ .pkt · ⬜ screenshots |
| 11.1 | [Static Routing — Part 1](labs/day-11-static-routing-part-1/) | Static routing across three routers | ✅ writeup · ⬜ .pkt · ✅ 6 screenshots |
| 11.2 | [Troubleshooting Static Routes — Part 2](labs/day-11-2-troubleshooting-static-routes/) | Static-route troubleshooting | ✅ writeup · ⬜ .pkt · ✅ 5 screenshots |
| 12 | [Life of a Packet](labs/day-12-life-of-a-packet/) | ICMP, ARP, Ethernet frames & routing | ✅ writeup · ⬜ .pkt · ✅ 9 screenshots |
| 15 | [VLSM — Variable Length Subnet Mask](labs/day-15-vlsm/) | VLSM subnetting / static routing | ✅ writeup · ✅ .pkt · ✅ 7 screenshots |
| 16 | [VLANs — Part 1](labs/day-16-vlans/) | Access VLANs / inter-VLAN routing | ✅ writeup · ✅ .pkt · ✅ 6 screenshots · ✅ gif |
| 17 | [VLANs — Part 2](labs/day-17-vlans/) | 802.1Q trunks / native VLAN / ROAS | ✅ writeup · ✅ .pkt · ✅ 5 screenshots · ✅ gif |
| 18 | [Multilayer Switching](labs/day-18-multilayer-switching/) | SVIs / routed ports / ip routing | ✅ writeup · ✅ .pkt · ✅ 5 screenshots · ✅ 2 gifs |
| 20 | [Analyzing STP](labs/day-20-analyzing-stp/) | 802.1D root / designated / alternate | ✅ writeup · ✅ .pkt · ✅ 5 screenshots |
| 21 | [Configuring Spanning Tree](labs/day-21-configuring-stp/) | PVST+ roots / cost / PortFast / BPDU Guard | ✅ writeup · ✅ .pkt · ✅ 6 screenshots |
| 22 | [Rapid STP](labs/day-22-rapid-stp/) | RSTP roles / edge · P2p · shared link types | ✅ writeup · ✅ .pkt · ✅ 9 screenshots |
| 23 | [EtherChannel](labs/day-23-etherchannel/) | LACP / PAgP / L3 static / src-dst-ip hash | ✅ writeup · ✅ .pkt · ✅ 16 screenshots |
| 24 | [Floating Static Routes](labs/day-24-floating-static/) | OSPF primary / AD 111 backup via ISP | ✅ writeup · ✅ .pkt · ✅ 7 screenshots · ✅ gif |
| 26 | [OSPF Part 1](labs/day-26-ospf-part-1/) | Single-area OSPFv2 / passive / O*E2 default | ✅ writeup · ✅ .pkt · ✅ 13 screenshots |
| 27 | [OSPF Part 2](labs/day-27-ospf-part-2/) | Interface OSPF / ref-bw 10000 / ASBR default | ✅ writeup · ✅ .pkt · ✅ 8 screenshots |
| 28 | [OSPF Part 3](labs/day-28-ospf-part-3/) | Network type / Hello timers / LSDB / default | ✅ writeup · ✅ .pkt · ✅ 9 screenshots |
| 29 | [HSRP Configuration](labs/day-29-hsrp/) | HSRPv2 VIP / Active-Standby / preempt | ✅ writeup · ✅ .pkt · ✅ 7 screenshots |
| 31 | [IPv6 Configuration Part 1](labs/day-31-ipv6-part-1/) | Dual-stack / ipv6 unicast-routing / /64 | ✅ writeup · ✅ .pkt · ✅ 3 screenshots · ✅ gif |
| 32 | [IPv6 Configuration Part 2](labs/day-32-ipv6-part-2/) | EUI-64 / ipv6 enable / FE80 statics | ✅ writeup · ✅ .pkt · ✅ 12 screenshots |
| 34 | [Standard ACLs](labs/day-34-standard-acls/) | Numbered + named standard ACLs / OSPF | ✅ writeup · ✅ .pkt · ✅ 12 screenshots |
| 35 | [Extended ACLs](labs/day-35-extended-acls/) | Proto / src / dst / port · closest to source | ✅ writeup · ✅ .pkt · ✅ 5 screenshots |
| 36 | [CDP & LLDP](labs/day-36-cdp-lldp/) | CDP map / enable LLDP both ends | ✅ writeup · ✅ .pkt · ✅ 10 screenshots |
| 37 | [NTP](labs/day-37-ntp/) | Client / MD5 auth / stratum 2→3 | ✅ writeup · ✅ .pkt · ✅ 7 screenshots |
| 39 | [DHCP](labs/day-39-dhcp/) | Server / client / ip helper-address | ✅ writeup · ✅ .pkt · ✅ 2 screenshots |
| 40 | [SNMP](labs/day-40-snmp/) | SNMPv2c Get/Set · sysUpTime / sysName / ifTable | ✅ writeup · ✅ .pkt · ✅ 7 screenshots |
| 41 | [Syslog](labs/day-41-syslog/) | Timestamps / terminal monitor / buffer 8192 / logging host | ✅ writeup · ✅ .pkt · ✅ 5 screenshots |
| 42 | [SSH](labs/day-42-ssh/) | RSA 2048 / SSH-only VTY / ACL permits PC1 only | ✅ writeup · ✅ .pkt · ✅ 3 screenshots |

*(rows added as labs are completed)*

## 🗂️ How each lab is documented

Every lab folder contains:

1. **`README.md`** — objective, topology, step-by-step config, verification, and what I learned.
2. **The `.pkt` file** — the actual Packet Tracer save, so anyone can open and inspect it.
3. **Evidence** — screenshots of the topology and successful verification (pings, `show` output, etc.), saved **inside the lab's own folder**.

## 📚 Study notes

Detailed notes live in [`notes/`](notes/). I take bulk notes roughly every 10 lectures (kept in Obsidian, exported here as markdown). See [`notes/README.md`](notes/README.md) for the index.

## 🧰 Tools & resources

- **Cisco Packet Tracer** — lab simulation
- **Jeremy's IT Lab** (CCNA 200-301 free course) — primary study path
- Official Cisco 200-301 exam topics

---

### Why this repo exists

Proof of work. Instead of just watching lectures, I build every topology, break it, fix it, and document it — so the learning sticks and there's a verifiable trail of what I've actually done.
