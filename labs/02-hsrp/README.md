# LAB 02 · HSRP Gateway Redundancy

**Level:** Intermediate · **Tools:** Cisco · Packet Tracer · **Time:** 45 min

<div dir="rtl">

**الهدف:** جوج routers كيعطيو gateway واحد (**VIP**). إلا طاح R1، R2 كياخد البلاصة و الـ user ما كيحس بوالو.

</div>

## Topology

![topology](topology.png)

Editable diagram: [`topology.excalidraw`](topology.excalidraw), open it on [excalidraw.com](https://excalidraw.com) (File → Open).

## IP plan

| Device | Interface / role | Address |
|---|---|---|
| R1 | G0/0 · Active | `10.0.10.2/24 · pri 110` |
| R2 | G0/0 · Standby | `10.0.10.3/24 · pri 100` |
| VIP | HSRP group 1 | `10.0.10.1` |
| PC1 | VLAN 10 | `10.0.10.10 · GW .1` |
| PC2 | VLAN 10 | `10.0.10.11 · GW .1` |

## Config

```cisco
! R1
interface g0/0
 ip address 10.0.10.2 255.255.255.0
 standby version 2
 standby 1 ip 10.0.10.1
 standby 1 priority 110
 standby 1 preempt
 no shutdown
! R2
interface g0/0
 ip address 10.0.10.3 255.255.255.0
 standby version 2
 standby 1 ip 10.0.10.1
 standby 1 priority 100
 standby 1 preempt
 no shutdown
```

## Verify

- `show standby brief`
- `ping -t 10.0.10.1`
- `shutdown R1 G0/0 → test`

---
© 2026 Mohamed Rouimi · ROUIMI NETWORK. All rights reserved. This content was produced by Mohamed Rouimi. Copying or redistributing it without written authorization is prohibited.
