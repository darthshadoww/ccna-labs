# Day 40 — SNMP

**Course:** Jeremy's IT Lab — CCNA 200-301
**Pairs with:** [labs/day-40-snmp](../labs/day-40-snmp/)

---

## Manager vs agent

- **Agent** = the device (R1). UDP **161**.
- **Manager** = NMS / MIB browser (PC1).
- **MIB** = the tree of OIDs. **Get** reads, **Set** writes, **Trap** (UDP **162**) is unsolicited from the agent.

SNMPv2c still uses a **community string**. v3 adds users / auth / privacy (not this lab).

## IOS

```
snmp-server community Cisco1 ro
snmp-server community Cisco2 rw
snmp-server location ROOM
snmp-server contact admin@lab
snmp-server host 192.168.1.1 Cisco2     ! trap destination (optional)
```

## OIDs used in this lab

| Name | OID |
|------|-----|
| sysDescr | `.1.3.6.1.2.1.1.1.0` |
| sysUpTime | `.1.3.6.1.2.1.1.3.0` |
| sysName | `.1.3.6.1.2.1.1.5.0` |
| ifNumber | `.1.3.6.1.2.1.2.1.0` |
| ifDescr | `.1.3.6.1.2.1.2.2.1.2` |

`.0` at the end is the **instance** (scalar). Tables add an index.

## Exam checklist

- [ ] UDP 161 (queries) / 162 (traps)
- [ ] `ro` vs `rw` community
- [ ] Get vs Set
- [ ] sysUpTime / sysName / ifNumber
- [ ] SNMPv2c = community; SNMPv3 = user-based
