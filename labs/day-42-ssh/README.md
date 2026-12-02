# Day 42 — SSH

**Topic:** Local login, RSA key, SSH-only VTY, standard ACL on the lines
**Simulator:** Cisco Packet Tracer — `Day 42 Lab - SSH.pkt`
**Course reference:** Jeremy's IT Lab — CCNA 200-301, Day 42

---

## 🎯 Objective

> Bring up a new SW2 from the console, then allow SSH only, and only from PC1.

## 🗺️ Topology

PC1 `192.168.1.1` — SW1 (VLAN 1 `.253`) — R1 `192.168.1.254` — `10.0.0.0/30` — R2 `192.168.2.254` — SW2 VLAN 1 `192.168.2.253`. Laptop1 is on SW2’s console.

**Tasks:**

1. Hostname **SW2**, enable secret **ccna**, user **jeremy** / **ccna**, VLAN 1 `192.168.2.253/24`, default gateway R2.
2. Console: `login local`, exec-timeout **5** minutes.
3. SSH: domain **jeremysitlab.com**, RSA **2048**, VTY local login, timeout 5, **SSH only**, and an ACL that permits **PC1 only**.

The prompt is already `SW2`, and both PC1 and R2 can ping `.253`, so the SVI is up. The screenshots cover the SSH and ACL half.

## 🧠 Lesson

SSH will not start until the switch has a hostname, a domain name, and an RSA key. The key label is `hostname.domain`.

| Piece | Command | What it does |
|-------|---------|--------------|
| Domain | `ip domain-name …` | finishes the key name |
| Key | `crypto key generate rsa` (2048) | turns SSH on |
| Who | `login local` | use the local username database |
| How | `transport input ssh` | drop Telnet |
| From where | `access-class 1 in` | filter the source of the session |

`access-class` is checked against the **source IP of the SSH client**, not the switch’s own address.

## 🛠️ Configuration

### SSH and the VTY ACL (from Laptop1)

```
ip domain-name jeremysitlab
crypto key generate rsa
! modulus 2048
access-list 1 permit host 192.168.1.1
line vty 0 15
 login local
 exec-timeout 5
 transport input ssh
 access-class 1 in
```

`crypto key generate rsa` at 2048 returned `[OK]`, then:

`%SSH-5-ENABLED: SSH 1.99 has been enabled`

The key was named **SW2.jeremysitlab**. The lab text asks for **jeremysitlab.com**. SSH still comes up; the domain is only part of the key name. Adding `.com` later means generating the key again.

![Domain, 2048-bit RSA, SSH-only VTY, ACL 1](day42-ssh-vty.png)

### Reachability, then the ACL

PC1 (`192.168.1.1`) pings `192.168.2.253`: first echo times out, then 3 replies. R2 also gets through (3/5). The VLAN 1 address answers.

![PC1 ping to SW2 VLAN 1](day42-pc1-ping.png)

R2 then tries `ssh -l jeremy 192.168.2.253` and gets **Connection refused by remote host**. That is the ACL. Standard ACL 1 permits only host `192.168.1.1`, and `access-class 1 in` applies it to the VTY. R2 is not PC1, so the implicit deny drops it before login.

![R2 can ping SW2; SSH is refused](day42-ssh-refused.png)

## ✅ Verification

| Check | Result |
|-------|--------|
| RSA 2048 | `[OK]`, key name `SW2.jeremysitlab` |
| SSH | `%SSH-5-ENABLED: SSH 1.99 has been enabled` |
| VTY | `login local`, `exec-timeout 5`, `transport input ssh` |
| ACL | `access-list 1 permit host 192.168.1.1` + `access-class 1 in` |
| PC1 → `.253` | ping works (first packet lost) |
| R2 → SSH | **refused** — not PC1, so the ACL is doing its job |
| Domain vs the lab text | configured `jeremysitlab`, task said `jeremysitlab.com` |

## 💡 What I learned

SSH needs the key before the VTY line matters. `transport input ssh` is what actually turns Telnet off. `access-class` on the VTY is how you limit *who may open the session*: PC1 is the only `permit`, so R2’s “connection refused” is a pass, not a broken SSH server. The domain string does not have to resolve; it is concatenated into the key name.

## 📎 Files in this lab

- `README.md` — this writeup
- `day42-ssh.pkt` — Packet Tracer save
- `day42-ssh-vty.png` — RSA key, SSH-only VTY, ACL
- `day42-pc1-ping.png` — PC1 can reach SW2
- `day42-ssh-refused.png` — R2 ping works, SSH refused
