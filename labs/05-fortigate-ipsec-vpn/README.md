# LAB 05 · Site-to-Site IPsec VPN

**Level:** Advanced · **Tools:** 2x FortiGate VM · **Time:** 90 min

<div dir="rtl">

**الهدف:** ربط جوج sites بـ **IPsec IKEv2** route-based. الـ LANs كيتواصلو مشفرين و بلا NAT.

</div>

## Topology

![topology](topology.png)

Editable diagram: [`topology.excalidraw`](topology.excalidraw), open it on [excalidraw.com](https://excalidraw.com) (File → Open).

## IP plan

| Device | Interface / role | Address |
|---|---|---|
| HQ-FGT | port1 · WAN | `203.0.113.2` |
| HQ-FGT | port2 · LAN-A | `10.1.0.1/24` |
| BR-FGT | port1 · WAN | `198.51.100.2` |
| BR-FGT | port2 · LAN-B | `10.2.0.1/24` |
| Phase 1 / 2 | IKEv2 | `AES256-SHA256 · DH14` |

## Config

```text
# HQ-FGT
config vpn ipsec phase1-interface
 edit "TO-BR"
  set interface "port1"
  set ike-version 2
  set remote-gw 198.51.100.2
  set proposal aes256-sha256
  set dhgrp 14
  set psksecret <strong-psk>
 next
end
config vpn ipsec phase2-interface
 edit "TO-BR-P2"
  set phase1name "TO-BR"
  set src-subnet 10.1.0.0 255.255.255.0
  set dst-subnet 10.2.0.0 255.255.255.0
 next
end
# + static route 10.2.0.0/24 → TO-BR
# + policies port2 ↔ TO-BR, NAT off
```

## Verify

- `diagnose vpn ike gateway list`
- `diagnose vpn tunnel list`
- `ping 10.2.0.10 (source 10.1.0.10)`

---
© 2026 Mohamed Rouimi · ROUIMI NETWORK. All rights reserved. This content was produced by Mohamed Rouimi. Copying or redistributing it without written authorization is prohibited.
