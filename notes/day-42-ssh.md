# Day 42 — SSH

**Course:** Jeremy's IT Lab — CCNA 200-301
**Pairs with:** [labs/day-42-ssh](../labs/day-42-ssh/)

---

## Requirements before SSH starts

1. Hostname
2. `ip domain-name`
3. `crypto key generate rsa` (2048 on modern IOS; Packet Tracer accepts it)
4. A local user (`username jeremy secret ccna`)
5. VTY `login local` and `transport input ssh`

The syslog line is `%SSH-5-ENABLED`. Version **1.99** means the device offers SSHv2 and still speaks v1. `ip ssh version 2` locks it to v2 when the IOS has that command.

## Lines

```
line con 0
 login local
 exec-timeout 5 0
line vty 0 15
 login local
 exec-timeout 5 0
 transport input ssh
 access-class 1 in
!
access-list 1 permit host 192.168.1.1
```

`exec-timeout 5` is 5 minutes and 0 seconds. `transport input ssh` removes Telnet. `access-class` filters the **client source**.

## Exam checklist

- [ ] Domain + RSA key before SSH
- [ ] `login local` vs the old `login` (line password)
- [ ] `transport input ssh` vs `telnet` vs `all` vs `none`
- [ ] `access-class` in on VTY, standard ACL, implicit deny
- [ ] SSH TCP **22**, Telnet TCP **23**
