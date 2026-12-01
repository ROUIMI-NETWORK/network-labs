# LAB 04 · FortiGate Zones + DMZ + VIP

**Level:** Intermediate · **Tools:** FortiGate VM · **Time:** 90 min

<div dir="rtl">

**الهدف:** 3 zones: **LAN**، **DMZ**، **WAN**. نشر الـ web server للإنترنت بـ **VIP**، و الـ DMZ ممنوع يدخل للـ LAN.

</div>

## Topology

![topology](topology.png)

Editable diagram: [`topology.excalidraw`](topology.excalidraw), open it on [excalidraw.com](https://excalidraw.com) (File → Open).

## IP plan

| Device | Interface / role | Address |
|---|---|---|
| port1 | WAN | `203.0.113.2/29 · GW .1` |
| port2 | LAN | `10.0.10.1/24` |
| port3 | DMZ | `172.16.50.1/24` |
| WEB-SRV | DMZ | `172.16.50.10` |
| VIP-WEB | port1 | `203.0.113.3:443 → .10:443` |

## Config

```text
config firewall vip
 edit "VIP-WEB"
  set extip 203.0.113.3
  set mappedip "172.16.50.10"
  set extintf "port1"
  set portforward enable
  set extport 443
  set mappedport 443
 next
end
# Policies (top → bottom)
# 1  port2 → port1  all      ACCEPT  NAT
# 2  port1 → port3  VIP-WEB  HTTPS   ACCEPT
# 3  port3 → port1  updates  ACCEPT  NAT
# 4  port3 → port2  all      DENY    log
# implicit deny     all      DENY    log
```

## Verify

- `diagnose sniffer packet any 'port 443' 4`
- `diagnose debug flow`
- `get system session list`

---
© 2026 Mohamed Rouimi · ROUIMI NETWORK. All rights reserved. This content was produced by Mohamed Rouimi. Copying or redistributing it without written authorization is prohibited.
