# LAB 01 · VLANs + Inter-VLAN Routing

**Level:** Beginner · **Tools:** Cisco · Packet Tracer · **Time:** 60 min

<div dir="rtl">

**الهدف:** قسم الـ LAN لـ جوج **VLANs**، و خلي R1 يروطي بيناتهم بـ **Router-on-a-Stick**.

</div>

## Topology

![topology](topology.png)

Editable diagram: [`topology.excalidraw`](topology.excalidraw), open it on [excalidraw.com](https://excalidraw.com) (File → Open).

## IP plan

| Device | Interface / role | Address |
|---|---|---|
| R1 | G0/0.10 | `10.0.10.1/24` |
| R1 | G0/0.20 | `10.0.20.1/24` |
| SW1 | G0/1 | `trunk 10,20 · native 99` |
| PC1 | Fa0/1 · VLAN 10 | `10.0.10.10 · GW .1` |
| PC2 | Fa0/2 · VLAN 20 | `10.0.20.10 · GW .1` |

## Config

```cisco
! SW1
vlan 10,20,99
interface fa0/1
 switchport mode access
 switchport access vlan 10
interface g0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20
! R1
interface g0/0.10
 encapsulation dot1Q 10
 ip address 10.0.10.1 255.255.255.0
interface g0/0.20
 encapsulation dot1Q 20
 ip address 10.0.20.1 255.255.255.0
```

## Verify

- `show vlan brief`
- `show interfaces trunk`
- `ping 10.0.20.10`

---
© 2026 Mohamed Rouimi · ROUIMI NETWORK. All rights reserved. This content was produced by Mohamed Rouimi. Copying or redistributing it without written authorization is prohibited.
