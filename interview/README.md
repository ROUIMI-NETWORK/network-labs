# 12 IT Interview Questions · Network & Security

الأسئلة اللي كيطرحو بزاف فالـ entretien التقني، مع الجواب المختصر اللي باغي يسمع الـ recruteur.

Carousel PDF: [`../carousels/ROUIMI-Interview-Questions-LinkedIn-Carousel.pdf`](../carousels/ROUIMI-Interview-Questions-LinkedIn-Carousel.pdf)

## Scenario

<div dir="rtl">

### 01. طرا **attack** دابا، شنو كتدير؟

**Identify → Contain → Eradicate → Recover → Lessons learned.** عزل الـ host و block الـ IOC، و ما تطفيش الـ server قبل ما تجمع الـ evidence.

</div>

<div dir="rtl">

### 02. دخلتي للـ **infra**، شنو كتدير فالشهر الأول؟

كنشوف قبل ما نبدل: **inventory، diagrams، backups، monitoring، access review**. من بعد quick wins موثقين و plan.

</div>

<div dir="rtl">

### 03. الـ users كيقولو **"Internet بطيء"**، فين كتبدا؟

**Scope** أولا: user واحد ولا كلشي؟ من بعد OSI من التحت: link، DNS، gateway، WAN utilization، firewall sessions.

</div>

<div dir="rtl">

### 04. **ransomware** فـ server، شنو أول حاجة؟

**Isolate** من الـ network (ماشي shutdown)، علم الـ incident team، تأكد من الـ **offline backups**، و ما تخلصش الـ ransom.

</div>

## Networking

<div dir="rtl">

### 05. الفرق بين **TCP** و **UDP**؟

**TCP**: connection-oriented، 3-way handshake، reliable (HTTP، SSH). **UDP**: بلا ack، سريع (DNS، VoIP، streaming).

</div>

<div dir="rtl">

### 06. شنو كيوقع منين كتكتب **www.google.com**؟

**DNS** → **ARP** للـ gateway → **TCP handshake** → **TLS** → **HTTP GET** → الـ response كيرجع و الـ browser كيعرض الصفحة.

</div>

<div dir="rtl">

### 07. **VLAN**، علاش كنستعملوها؟

**Segmentation** فالـ L2: broadcast domain صغير، security أحسن، و الـ inter-VLAN كيدوز من router ولا firewall فين كتحط الـ policies.

</div>

<div dir="rtl">

### 08. **OSPF** vs **BGP**؟

**OSPF**: IGP link-state وسط الـ AS، converge سريع. **BGP**: path-vector بين الـ AS، policy-based (ISP، multi-homing).

</div>

## Security · Firewall · Vpn

<div dir="rtl">

### 09. **IDS** vs **IPS**؟

**IDS**: out-of-band، كيكتاشف و كيعطي alert. **IPS**: inline، كيبلوكي الـ traffic. الـ IPS خاصو tuning باش ما يكونش false positive.

</div>

<div dir="rtl">

### 10. شنو هو **Zero Trust**؟

**Never trust, always verify**: identity، device posture، **least privilege** و **micro-segmentation**. حتى اللي داخل الـ LAN ما موثوقش.

</div>

<div dir="rtl">

### 11. **IPsec**: phase 1 vs phase 2؟

**Phase 1 (IKE SA)**: authentication و secure channel. **Phase 2 (IPsec SA)**: كتشفر الـ data و فيها الـ selectors ديال الـ subnets.

</div>

<div dir="rtl">

### 12. الـ **VPN up** و الـ traffic ما كيدوزش؟

شوف بالترتيب: **routing**، **firewall policy**، **NAT** (خاص NAT exemption)، الـ **phase 2 selectors**، و الـ **MTU**.

</div>

---
© 2026 Mohamed Rouimi · ROUIMI NETWORK. All rights reserved. This content was produced by Mohamed Rouimi. Copying or redistributing it without written authorization is prohibited.
