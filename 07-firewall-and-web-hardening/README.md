# 07 - Firewall and Web Hardening

## Objective

Configure firewalls at three layers (network, host, application) and check the result with an external vulnerability scan.

## Environment and tools

- OPNsense installed locally in a VirtualBox VM, managed from Kali Linux over its LAN interface
- Windows 11 with Windows Defender Firewall and Windows Security (host)
- WordPress with Wordfence (application), in a cloud environment I own
- PentestTools website scanner (external check)

## What I did

1. OPNsense, local lab: created the MAIL_IN_PORTS alias and two WAN rules, both applied: Block IPv6/TCP from the Internet to the LAN network on the mail ports, and Pass IPv4 from the Internet to the firewall's own LAN address only, with logging enabled. The functional IPv6 test from the Internet was not executed.
2. Windows Defender Firewall: created two inbound block rules for ping, one for IPv4 and one for IPv6, limited to Echo Request and applied on all profiles; an IPv4 ping test from Kali afterwards got no replies.
3. Reviewed the Windows Security posture on the host.
4. Hardened a WordPress site with Wordfence: login protection and automatic blocking of IPs after repeated login failures, and reviewed the blocking log and live traffic.
5. Ran an external scan with PentestTools against the hardened site to check the result from the outside: overall risk rated Low and no critical or high findings in the tests performed. This was the Light scan, which does not test SQLi, XSS, command injection or XXE, so it is a limited check, not a security guarantee.

## What I learned

- Defense in depth is concrete: the same attack has to pass network rules, host rules and application rules.
- In OPNsense, "LAN address" (the firewall's own address) and "LAN network" (everything behind it) are very different destinations; mixing them up opens the whole network.
- Wordfence shows real attack traffic immediately; automated login attacks against WordPress are constant, not hypothetical.
- An external scan closes the loop with an outside view, within the limits of what the scanner actually tests.

## Screenshots

- `1-01-opnsense-rules.png` - OPNsense WAN rule configuration (Block IPv6 to mail ports)
- `2-02-windows-icmp-rule-wizard.png` - Windows inbound rule wizard: selecting ICMPv4 Echo Request
- `27-03-windows-firewall.png` - the two ping-block rules active in Windows inbound rules
- `3-04-advanced-protection.png` - Windows Security posture
- `4-05-pentest-scan-summary.png` - external scan result (Low risk, limited Light scan)
- `5-07-wordfence-blocking.png` - Wordfence automatic IP blocking

---

# 07 - Firewall si intarirea aplicatiilor web

## Obiectiv

Configurarea firewallurilor pe trei niveluri (retea, host, aplicatie) si verificarea rezultatului cu un scan extern de vulnerabilitati.

## Mediu si unelte

- OPNsense instalat local intr-o masina virtuala VirtualBox, administrat din Kali Linux prin interfata LAN
- Windows 11 cu Windows Defender Firewall si Windows Security (host)
- WordPress cu Wordfence (aplicatie), intr-un mediu cloud detinut de mine
- Scannerul de site-uri PentestTools (verificare externa)

## Ce am facut

1. OPNsense, laborator local: am creat aliasul MAIL_IN_PORTS si doua reguli pe WAN, ambele aplicate: Block IPv6/TCP din Internet catre reteaua LAN pe porturile de e-mail si Pass IPv4 din Internet doar catre adresa LAN proprie a firewallului, cu jurnalizare activata. Testul functional IPv6 din Internet nu a fost executat.
2. Windows Defender Firewall: am creat doua reguli inbound de blocare a pingului, una pentru IPv4 si una pentru IPv6, limitate la Echo Request si aplicate pe toate profilele; un test de ping IPv4 din Kali ulterior nu a primit raspunsuri.
3. Am verificat postura de securitate Windows pe host.
4. Am intarit un site WordPress cu Wordfence: protectie la logare si blocarea automata a IP-urilor dupa esecuri repetate, plus analiza jurnalului de blocari si a traficului live.
5. Am rulat un scan extern cu PentestTools impotriva site-ului intarit: risc general Low si nicio constatare critica sau ridicata in testele efectuate. A fost scanarea Light, care nu testeaza SQLi, XSS, command injection sau XXE, deci este o verificare limitata, nu o garantie de securitate.

## Ce am invatat

- Apararea in adancime este concreta: acelasi atac trebuie sa treaca de reguli de retea, de host si de aplicatie.
- In OPNsense, "LAN address" (adresa proprie a firewallului) si "LAN network" (tot ce e in spatele lui) sunt destinatii foarte diferite; confundarea lor deschide toata reteaua.
- Wordfence arata traficul real de atac imediat; atacurile automate de logare impotriva WordPress sunt constante, nu ipotetice.
- Un scan extern inchide cercul cu o perspectiva exterioara, in limitele a ceea ce testeaza efectiv scannerul.
