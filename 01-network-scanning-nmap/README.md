# 01 - Network Scanning with Nmap

## Objective

Learn host discovery and port scanning on my own network: find live interfaces, check routing, and enumerate open ports and services on the local router.

## Environment and tools

- Kali Linux VM on my home network (192.168.1.0/24)
- Nmap 7.99

## What I did

1. Checked the VM network configuration (`ip addr`, routing table) to confirm the interface and subnet before scanning.
2. Ran a basic scan against the router (`nmap 192.168.1.1`): 995 closed ports, telnet (23) filtered, DNS (53), HTTP (80) and HTTPS (443) open, plus one unknown service on 52869.
3. Verified a single port directly (`nmap -p 80 192.168.1.1`).
4. Ran a service/version scan (`nmap -sV 192.168.1.1`) to identify what software sits behind each open port.

## What I learned

- The difference between open, closed and filtered port states and what each one tells an attacker.
- A home router exposes more than expected: the admin interface (80/443) and DNS answer on the LAN side.
- `-sV` version detection turns a port list into a real attack-surface picture.

## Screenshots

- `1-01-interface-routing.png` - interface and routing check before scanning
- `1-02-basic-port-scan.png` - basic scan of the router
- `6-03-service-version-scan.png` - service and version detection

---

# 01 - Scanarea retelei cu Nmap

## Obiectiv

Invatarea descoperirii hosturilor si a scanarii porturilor in reteaua proprie: identificarea interfetelor active, verificarea rutarii si enumerarea porturilor si serviciilor deschise pe routerul local.

## Mediu si unelte

- Masina virtuala Kali Linux in reteaua de acasa (192.168.1.0/24)
- Nmap 7.99

## Ce am facut

1. Am verificat configuratia de retea a masinii virtuale (`ip addr`, tabela de rutare) inainte de scanare.
2. Am rulat o scanare de baza pe router (`nmap 192.168.1.1`): 995 de porturi inchise, telnet (23) filtrat, DNS (53), HTTP (80) si HTTPS (443) deschise, plus un serviciu necunoscut pe 52869.
3. Am verificat direct un singur port (`nmap -p 80 192.168.1.1`).
4. Am rulat o scanare de servicii si versiuni (`nmap -sV 192.168.1.1`).

## Ce am invatat

- Diferenta dintre starile open, closed si filtered si ce spune fiecare unui atacator.
- Un router de acasa expune mai mult decat te astepti: interfata de administrare si DNS raspund in LAN.
- Detectia de versiune `-sV` transforma o lista de porturi intr-o imagine reala a suprafetei de atac.
