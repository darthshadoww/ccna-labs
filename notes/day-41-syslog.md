# Day 41 — Syslog

**Course:** Jeremy's IT Lab — CCNA 200-301
**Pairs with:** [labs/day-41-syslog](../labs/day-41-syslog/)

---

## Message format

`*Feb 28, 17:08:54.088: %LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to administratively down`

| Piece | Meaning |
|-------|---------|
| timestamp | only if `service timestamps log …` |
| LINK | facility |
| 5 | severity |
| CHANGED | mnemonic |

## Severity (lower = worse)

| # | Keyword |
|--:|---------|
| 0 | emergency |
| 1 | alert |
| 2 | critical |
| 3 | error |
| 4 | warning |
| 5 | notification |
| 6 | informational |
| 7 | debugging |

A trap/console/monitor level includes that level **and everything more severe**. `debugging` = all. `notifications` = 0–5, not 6 or 7.

## IOS

```
service timestamps log datetime msec
service timestamps debug datetime msec
logging buffered 8192
logging console notifications
logging monitor informational
logging host 192.168.1.100
logging trap debugging
```

On a VTY session (not in config mode as a permanent setting):

```
terminal monitor
```

`logging monitor` sets the severity **allowed** on VTY lines. `terminal monitor` turns display **on for this session**. Packet Tracer omits the `logging monitor` command and leaves monitor logging on; you still need `terminal monitor`.

## Exam checklist

- [ ] Severity 0–7, and that the digit sits in `%FACILITY-SEV-MNEMONIC`
- [ ] Console vs monitor vs buffer vs `logging host`
- [ ] `terminal monitor` is per session, privilege exec
- [ ] `logging trap` filters what the server receives
- [ ] Syslog UDP **514**
