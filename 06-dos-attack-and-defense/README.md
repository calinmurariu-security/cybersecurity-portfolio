# 06 - DoS Attack and Defense

## Objective

Run denial-of-service attacks at both the network/transport layer (L4) and the application layer (L7) against my own cloud server, observe the impact in real time, then mitigate the attacks on the server.

## Environment and tools

- Kali Linux attacker VM
- My own cloud server as the target (its public IP is masked in all screenshots)
- hping3 (ICMP/TCP SYN/UDP probes and SYN floods), GoldenEye (HTTP floods)
- htop for real-time resource monitoring on the server
- Defense: kernel SYN cookies and iptables rate limiting

## What I did

1. Probed the server with hping3: raw ICMP, TCP SYN on port 80 (half-open connections), UDP on port 53.
2. Ran an optimized SYN flood (`--rand-source`, microsecond intervals, tuned so the local VM stayed responsive), then a fragmented SYN variant to test firewall evasion.
3. Ran application-layer attacks with GoldenEye: a simple HTTP Keep-Alive flood, an advanced one (50 workers, 100 connections, random URLs), and a hybrid attack combining GoldenEye with the SYN flood in parallel.
4. Monitored CPU and RAM on the server with htop during the attacks.
5. Mitigated on the server: enabled SYN cookies in the kernel (`net.ipv4.tcp_syncookies=1`) and added iptables rules capping new SYN connections per source (10/s with a burst of 20, DROP above the limit). Verified with `iptables -L INPUT -v -n`: the counters showed the malicious traffic being dropped.

## What I learned

- The difference between network-layer floods (SYN) and application-layer attacks (HTTP): the second needs far less bandwidth and looks like normal traffic.
- SYN cookies let a server survive SYN floods without filling its connection table.
- Rate limiting with iptables is a first line, not a full solution; real DoS defense needs upstream filtering.

## Screenshots

- `1-01-goldeneye-setup.png` - setting up GoldenEye on the attacker VM

---

# 06 - Atac DoS si aparare

## Obiectiv

Rularea de atacuri denial-of-service atat la nivelul retea/transport (L4), cat si la nivelul aplicatie (L7), impotriva propriului server cloud, observarea impactului in timp real si atenuarea atacurilor pe server.

## Mediu si unelte

- Masina atacator Kali Linux
- Propriul server cloud ca tinta (IP-ul public este mascat in toate capturile)
- hping3 (sonde ICMP/TCP SYN/UDP si SYN flood), GoldenEye (HTTP flood)
- htop pentru monitorizarea resurselor in timp real pe server
- Aparare: SYN cookies in kernel si limitarea ratei cu iptables

## Ce am facut

1. Am sondat serverul cu hping3: ICMP brut, TCP SYN pe portul 80 (conexiuni half-open), UDP pe portul 53.
2. Am rulat un SYN flood optimizat (`--rand-source`, intervale de microsecunde, reglat astfel incat masina virtuala locala sa ramana responsiva), apoi o varianta cu SYN fragmentat pentru testarea evitarii firewallului.
3. Am rulat atacuri la nivel de aplicatie cu GoldenEye: un flood HTTP Keep-Alive simplu, unul avansat (50 de workeri, 100 de conexiuni, URL-uri aleatorii) si un atac hibrid combinand GoldenEye cu SYN flood in paralel.
4. Am monitorizat CPU si RAM pe server cu htop in timpul atacurilor.
5. Am atenuat pe server: am activat SYN cookies in kernel (`net.ipv4.tcp_syncookies=1`) si am adaugat reguli iptables care limiteaza conexiunile SYN noi per sursa (10/s cu burst de 20, DROP peste limita). Am verificat cu `iptables -L INPUT -v -n`: contoarele au aratat traficul malitios blocat.

## Ce am invatat

- Diferenta dintre floodurile la nivel de retea (SYN) si atacurile la nivel de aplicatie (HTTP): al doilea are nevoie de mult mai putina latime de banda si arata ca trafic normal.
- SYN cookies lasa serverul sa supravietuiasca unui SYN flood fara sa umple tabela de conexiuni.
- Limitarea ratei cu iptables este prima linie de aparare, nu o solutie completa; apararea reala impotriva DoS cere filtrare upstream.
