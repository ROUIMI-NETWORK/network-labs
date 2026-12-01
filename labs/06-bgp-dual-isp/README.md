# LAB 06 · BGP Dual-ISP Internet Edge

**Level:** Advanced · **Tools:** Cisco · GNS3 / EVE-NG · **Time:** 90 min

<div dir="rtl">

**الهدف:** جوج ISPs بـ **eBGP**: ISP1 هو الـ primary، ISP2 backup، و الـ failover كيوقع أوتوماتيك.

</div>

## Topology

![topology](topology.png)

Editable diagram: [`topology.excalidraw`](topology.excalidraw), open it on [excalidraw.com](https://excalidraw.com) (File → Open).

## IP plan

| Device | Interface / role | Address |
|---|---|---|
| EDGE ↔ ISP1 | AS 65001 ↔ AS 100 | `198.51.100.0/30 (.2 / .1)` |
| EDGE ↔ ISP2 | AS 65001 ↔ AS 200 | `192.0.2.0/30 (.2 / .1)` |
| LAN | public prefix | `203.0.113.0/24` |
| Inbound | via ISP1 | `local-pref 200` |
| Outbound | via ISP2 | `AS-path prepend x2` |

## Config

```cisco
ip prefix-list MY-NET permit 203.0.113.0/24
ip route 203.0.113.0 255.255.255.0 Null0
!
route-map ISP1-IN permit 10
 set local-preference 200
route-map ISP1-OUT permit 10
 match ip address prefix-list MY-NET
route-map ISP2-OUT permit 10
 match ip address prefix-list MY-NET
 set as-path prepend 65001 65001
!
router bgp 65001
 network 203.0.113.0 mask 255.255.255.0
 neighbor 198.51.100.1 remote-as 100
 neighbor 198.51.100.1 route-map ISP1-IN in
 neighbor 198.51.100.1 route-map ISP1-OUT out
 neighbor 192.0.2.1 remote-as 200
 neighbor 192.0.2.1 route-map ISP2-OUT out
```

## Verify

- `show ip bgp summary`
- `show ip bgp`
- `show ip route bgp`

---
© 2026 Mohamed Rouimi · ROUIMI NETWORK. All rights reserved. This content was produced by Mohamed Rouimi. Copying or redistributing it without written authorization is prohibited.
