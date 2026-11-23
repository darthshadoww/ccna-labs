# Day 40 — SNMP

**Topic:** SNMPv2c communities, MIB Get / Set, sysUpTime / sysName / ifTable
**Simulator:** Cisco Packet Tracer — `Day 40 Lab - SNMP.pkt`
**Course reference:** Jeremy's IT Lab — CCNA 200-301, Day 40

---

## 🎯 Objective

> Turn R1 into an SNMP agent (`Cisco1` read-only, `Cisco2` read/write). From PC1’s **MIB Browser**, **Get** uptime, hostname, and interfaces, then **Set** the hostname.

Packet Tracer’s SNMP is limited — the GUI browser is the path that actually works here.

## 🗺️ Topology

R1 `192.168.1.254/24` — SW1 — PC1 `.1`. UDP **161** to the router.

**Tasks:**

1. Communities on R1: RO **Cisco1**, RW **Cisco2**.
2. SNMP **Get** from PC1: uptime, hostname, how many interfaces, which interfaces (plus anything else in the MIB).
3. SNMP **Set** from PC1 to change R1’s hostname.

![Day 40 topology — SNMP Get/Set from PC1](day40-topology.png)

## 🧠 Lesson

SNMP is a manager (PC) talking to an agent (R1) using **OIDs** in a **MIB**. SNMPv2c still uses a **community string** as the password.

| | Get | Set |
|--|-----|-----|
| Need | RO community (`Cisco1`) | RW community (`Cisco2`) |
| Example | `.sysUpTime.0` | `.sysName.0` |

Common OIDs (MIB-2 `system` / `interfaces`):

| Object | OID | This lab |
|--------|-----|----------|
| sysUpTime | `.1.3.6.1.2.1.1.3.0` | 17 h 13 min |
| sysName | `.1.3.6.1.2.1.1.5.0` | `R1` |
| ifNumber | `.1.3.6.1.2.1.2.1.0` | **4** |
| ifDescr | `.1.3.6.1.2.1.2.2.1.2` | Vlan1, G0/0, G0/1, G0/2 |

## 🛠️ Configuration

### 1 — R1 agent

```
snmp-server community Cisco1 ro
snmp-server community Cisco2 rw
```

MIB Browser on PC1: Address `192.168.1.254`, port **161**, Read `Cisco1`, Write `Cisco2`, SNMPv2.

### 2 — Gets

**Uptime** — `.sysUpTime.0` → TimeTicks, **17 hours 13 minutes**.

![Get sysUpTime from 192.168.1.254](day40-sysuptime.png)

**Hostname** — `.sysName.0` → **R1**.

![Get sysName = R1](day40-sysname.png)

**How many interfaces** — `.ifNumber.0` → **4**.

![Get ifNumber = 4](day40-ifnumber.png)

**Which interfaces** — walk `ifDescr`: Vlan1, GigabitEthernet0/0, G0/1, G0/2.

![Get ifDescr — four interface names](day40-ifdescr.png)

PC CLI `snmpget` in this PT image returns **No such name error** even with a valid OID. Use the MIB Browser.

![PC snmpget — PT CLI is unreliable; browser works](day40-snmpget.png)

### 3 — Set hostname

Operation **Set** on `.sysName.0` (needs **Cisco2**). Same object as the Get.

![Set sysName (RW community)](day40-sysname-set.png)

## ✅ Verification

| Check | Expected |
|-------|----------|
| Get `.sysUpTime.0` | TimeTicks (R1 has been up) |
| Get `.sysName.0` | `R1` (until you Set a new name) |
| Get `.ifNumber.0` | 4 |
| Get `ifDescr` | Vlan1 + G0/0–G0/2 |
| Set `.sysName.0` | needs RW `Cisco2`; RO `Cisco1` cannot write |

## 💡 What I learned

A community is just a shared secret: **`ro`** for Get, **`rw`** for Set. The MIB tree is how you find the OID (sysUpTime, sysName, ifNumber, ifDescr) instead of memorizing the numbers. Packet Tracer’s **MIB Browser** is the working client; `snmpget` on the PC CLI was a dead end. Set uses the **same OID** as Get — only the operation and community change.

## 📎 Files in this lab

- `README.md` — this writeup
- `day40-snmp.pkt` — Packet Tracer save
- `day40-topology.png` — topology + tasks (main photo)
- `day40-sysuptime.png` / `day40-sysname.png` / `day40-ifnumber.png` / `day40-ifdescr.png`
- `day40-sysname-set.png` — Set on sysName
- `day40-snmpget.png` — CLI snmpget miss
