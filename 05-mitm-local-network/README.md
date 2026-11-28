# 05 - Man-in-the-Middle on a Local Network

## Objective

Intercept traffic between machines on my own LAN to understand what an attacker on the same network can and cannot see, then build and test detection.

## Environment and tools

- Kali Linux attacker VM and lab victim machines on my own 192.168.1.0/24 network
- arp-scan, arpspoof, bettercap, Yersinia, Wireshark
- arpwatch and a custom Bash script for detection and blocking

## What I did

1. Prepared the Kali environment and mapped the network with arp-scan to list target IPs and MACs.
2. Ran an ARP spoofing attack with arpspoof so traffic between two devices flowed through the attacker VM, and captured and analyzed the intercepted packets in Wireshark.
3. Observed what is visible in intercepted HTTPS traffic: with TLS, content stays encrypted, but metadata leaks. The sniffer shows the SNI hostname of every site the victim contacts, enough to profile browsing without decrypting anything.
4. Mapped the network passively through mDNS/zeroconf traffic: device names, services and operating systems announce themselves constantly (computers, speakers, TVs, phones).
5. Ran DHCP attacks with Yersinia: DHCP starvation to exhaust the router's address pool, then a rogue DHCP server to control the network settings handed to new devices.
6. Defense: installed arpwatch to detect network anomalies and wrote a Bash script that automatically blocks the attacker's MAC address, then tested the defense by evading it with MAC spoofing and confirming the script detected and blocked the new addresses repeatedly.

## What I learned

- ARP spoofing on a LAN is trivially easy because ARP has no authentication.
- TLS protects content, not metadata: SNI alone reveals which services a machine talks to.
- DHCP is an equally exposed control plane: starvation and rogue servers need no credentials.
- Home networks announce themselves loudly through mDNS; passive listening builds a full device inventory.

## Screenshots

- `18-01-bettercap-arp-spoof.png` - sniffer view showing intercepted SNI and mDNS traffic
- `21-02-https-sni-capture.png` - HTTPS metadata visible despite encryption
- `1-03-mdns-zeroconf-discovery.png` - passive device discovery via mDNS
- `2-04-network-interfaces.png` - attacker VM network configuration

---

# 05 - Man-in-the-Middle in reteaua locala

## Obiectiv

Interceptarea traficului dintre masinile din reteaua proprie pentru a intelege ce poate si ce nu poate vedea un atacator din aceeasi retea, apoi construirea si testarea detectiei.

## Mediu si unelte

- Masina atacator Kali Linux si masini victima de laborator in reteaua proprie 192.168.1.0/24
- arp-scan, arpspoof, bettercap, Yersinia, Wireshark
- arpwatch si un script Bash propriu pentru detectie si blocare

## Ce am facut

1. Am pregatit mediul Kali si am cartografiat reteaua cu arp-scan pentru a lista IP-urile si MAC-urile tinta.
2. Am rulat un atac ARP spoofing cu arpspoof, astfel incat traficul dintre doua dispozitive sa treaca prin masina atacator, si am capturat si analizat pachetele interceptate in Wireshark.
3. Am observat ce se vede in traficul HTTPS interceptat: cu TLS, continutul ramane criptat, dar metadatele se scurg. Snifferul arata hostname-ul SNI al fiecarui site contactat, suficient pentru a profila navigarea fara a decripta nimic.
4. Am cartografiat reteaua pasiv prin trafic mDNS/zeroconf: numele dispozitivelor, serviciile si sistemele de operare se anunta constant (calculatoare, boxe, televizoare, telefoane).
5. Am rulat atacuri DHCP cu Yersinia: DHCP starvation pentru a epuiza spatiul de adrese al routerului, apoi un server DHCP fals (rogue) pentru a controla setarile de retea date dispozitivelor noi.
6. Aparare: am instalat arpwatch pentru detectia anomaliilor si am scris un script Bash care blocheaza automat adresa MAC a atacatorului, apoi am testat apararea evitand-o prin MAC spoofing si confirmand ca scriptul detecteaza si blocheaza repetat noile adrese.

## Ce am invatat

- ARP spoofingul intr-un LAN este trivial de usor pentru ca ARP nu are autentificare.
- TLS protejeaza continutul, nu metadatele: doar SNI-ul dezvaluie cu ce servicii vorbeste o masina.
- DHCP este un plan de control la fel de expus: starvationul si serverele rogue nu au nevoie de credentiale.
- Retelele de acasa se anunta zgomotos prin mDNS; ascultarea pasiva construieste un inventar complet al dispozitivelor.
