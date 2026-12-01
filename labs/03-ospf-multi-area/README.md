# LAB 03 · OSPF Multi-Area

**Level:** Intermediate · **Tools:** Cisco · PT / GNS3 · **Time:** 60 min

<div dir="rtl">

**الهدف:** 3 routers فـ جوج **areas**. R2 هو الـ **ABR** و كيدير summary لـ Area 1 فـ Area 0.

</div>

## Topology

![topology](topology.png)

Editable diagram: [`topology.excalidraw`](topology.excalidraw), open it on [excalidraw.com](https://excalidraw.com) (File → Open).

## IP plan

| Device | Interface / role | Address |
|---|---|---|
| R1 ↔ R2 | G0/0 ↔ G0/0 | `10.0.12.0/30 (.1 / .2)` |
| R2 ↔ R3 | G0/1 ↔ G0/0 | `10.0.23.0/30 (.1 / .2)` |
| R1 | G0/1 · LAN1 | `10.1.1.1/24` |
| R3 | G0/1 · LAN3 | `10.3.3.1/24` |
| Router-IDs | R1 / R2 / R3 | `1.1.1.1 / 2.2.2.2 / 3.3.3.3` |

## Config

```cisco
! R1
router ospf 1
 router-id 1.1.1.1
 network 10.0.12.0 0.0.0.3 area 1
 network 10.1.1.0 0.0.0.255 area 1
 passive-interface g0/1
! R2 (ABR)
router ospf 1
 router-id 2.2.2.2
 network 10.0.12.0 0.0.0.3 area 1
 network 10.0.23.0 0.0.0.3 area 0
 area 1 range 10.1.0.0 255.255.0.0
! R3
router ospf 1
 router-id 3.3.3.3
 network 10.0.23.0 0.0.0.3 area 0
 network 10.3.3.0 0.0.0.255 area 0
 passive-interface g0/1
```

## Verify

- `show ip ospf neighbor`
- `show ip route ospf`
- `O IA 10.1.0.0/16 on R3`

---
© 2026 Mohamed Rouimi · ROUIMI NETWORK. All rights reserved. This content was produced by Mohamed Rouimi. Copying or redistributing it without written authorization is prohibited.
