# Day 41 — Syslog

**Topic:** Console logging, timestamps, `terminal monitor`, buffer, remote syslog
**Simulator:** Cisco Packet Tracer — `Day 41 Lab - Syslog.pkt`
**Course reference:** Jeremy's IT Lab — CCNA 200-301, Day 41

---

## 🎯 Objective

> Watch syslog on R1’s console, timestamp it, get the same messages on a Telnet session, store them in an 8192-byte buffer, and send severity **debugging** to SRV1.

## 🗺️ Topology

`192.168.1.0/24` — PC1 `.12` — SW1 — R1 G0/0 `.1`. SRV1 `.100`. PC2 is on R1’s **console**.

Login: user **jeremy** / **ccna**, enable **ccna**.

**Tasks:**

1. From PC2’s console: shut G0/0, read the syslog, `no shut`, note the severity, turn on log timestamps.
2. Telnet from PC1 to `192.168.1.1`, bring up G0/1, then figure out why the session stays quiet.
3. `logging buffered 8192`.
4. Send logs to SRV1 (`192.168.1.100`) at level **debugging**.

![Day 41 topology — console PC2, Telnet PC1, syslog server SRV1](day41-topology.png)

## 🧠 Lesson

A syslog line is `%FACILITY-SEVERITY-MNEMONIC`. The digit is the level. Lower number = more serious.

| Level | Name | Seen here |
|------:|------|-----------|
| 3 | Error | `%LINK-3-UPDOWN` (link down / up) |
| 5 | Notification | `%LINK-5-CHANGED` (admin down), `%LINEPROTO-5-UPDOWN`, `%SYS-5-CONFIG_I` |
| 7 | Debugging | what `logging trap debugging` is willing to send |

Where the same message can go:

| Destination | Command | This lab |
|-------------|---------|----------|
| Console | on by default | PC2 saw G0/0 immediately |
| VTY (Telnet) | `terminal monitor` this session | PC1 was silent until this |
| RAM buffer | `logging buffered 8192` | confirmed size 8192 |
| Syslog server | `logging host` + `logging trap` | SRV1 `.100`, trap debugging |

## 🛠️ Configuration

### 1 — Console (PC2)

```
service timestamps log datetime msec
interface g0/0
 shutdown
 no shutdown
```

`service timestamps log datetime msec` stamps each log with date, time, and milliseconds. After that, shutting G0/0 prints:

`%LINK-5-CHANGED` … administratively down  
`%LINEPROTO-5-UPDOWN` … down

**Severity of those two is 5 — Notifications.** Bringing the link back up is the same level on the line protocol, and the link itself uses `%LINK-3-UPDOWN` (severity **3**, Errors) when it leaves the admin-down state.

![Timestamps on, then G0/0 shutdown syslog](day41-console-timestamps.png)

![no shutdown — link and line protocol back up](day41-console-noshut.png)

### 2 — Telnet (PC1)

Telnet to `192.168.1.1`, log in, enable, then:

```
interface g0/1
 no shutdown
 do terminal monitor
 shutdown
 no shutdown
```

G0/1 was unused, so `no shutdown` is required before it can log a real state change. The session still stayed quiet: **console logging does not copy itself onto a VTY line.** Packet Tracer has no `logging monitor` command (monitor logging is already on). The session still needs `terminal monitor`. After `do terminal monitor`, the same `%LINK-5-CHANGED` / `%LINK-3-UPDOWN` lines show up inside the Telnet window.

![Telnet: quiet until terminal monitor, then G0/1 syslog](day41-terminal-monitor.png)

### 3 and 4 — Buffer and SRV1

```
logging buffered 8192
logging host 192.168.1.100
logging trap debugging
```

R1 answers the buffer change itself:

`%SYS-5-LOG_CONFIG_CHANGE: Buffer logging: … size (8192)`

`logging trap debugging` sets the **maximum** severity sent to the server (0 through 7). Default trap is informational, which would drop level 7.

![Buffer 8192, logging host 192.168.1.100, trap debugging](day41-buffer-host.png)

## ✅ Verification

| Check | Result |
|-------|--------|
| G0/0 shut / no shut on the console | `%LINK-5` and `%LINEPROTO-5`, then up |
| Timestamps | `*Feb 28, 17:08:34.088:` style (datetime msec) |
| Severity of the admin-down messages | **5** (Notifications) |
| Telnet before `terminal monitor` | no syslog |
| Telnet after `terminal monitor` | G0/1 logs appear |
| Buffer | size **8192** in the config-change log |
| Remote server | `logging host 192.168.1.100`, trap **debugging** |

## 💡 What I learned

The number in `%LINK-5-CHANGED` is the severity, not a sequence number. The console shows logs by default; a Telnet window does not, until `terminal monitor` for **that** session. `logging buffered 8192` is local RAM. `logging host` plus `logging trap debugging` is what actually ships the messages to SRV1, including debugging.

## 📎 Files in this lab

- `README.md` — this writeup
- `day41-syslog.pkt` — Packet Tracer save
- `day41-topology.png` — topology + tasks (main photo)
- `day41-console-timestamps.png` / `day41-console-noshut.png`
- `day41-terminal-monitor.png`
- `day41-buffer-host.png`
