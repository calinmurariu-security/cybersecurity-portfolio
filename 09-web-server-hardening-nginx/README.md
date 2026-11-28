# 09 - Web Server Hardening with Nginx on Linux

## Objective

Configure and harden a web server on Kali Linux, applying least privilege and reducing information disclosure. Course assignment from my own study materials.

## What I did

1. **Global Nginx hardening** (`/etc/nginx/nginx.conf`): hid the exact version from HTTP headers (`server_tokens off;`) to make reconnaissance harder, allowed only modern protocols (`ssl_protocols TLSv1.2 TLSv1.3;`, removing SSLv3/TLS 1.0/1.1 against downgrade attacks), and enforced the server's strongest ciphers (`ssl_prefer_server_ciphers on;`).
2. **HTTPS with a self-signed certificate**: generated a 2048-bit RSA key and a one-year self-signed certificate with `openssl`, then configured the virtual host (`/etc/nginx/sites-available/default`) to redirect all HTTP traffic (port 80) with a permanent 301 redirect to HTTPS (port 443) with the strict TLS settings applied.
3. **Network-level firewall (ufw)**: default-deny on all incoming connections, with explicit allow rules only for SSH (22), HTTP (80) and HTTPS (443).
4. **Validation on localhost**: `ss -tulpn` showed the observed listening ports (Nginx on 80/443), and `curl -I https://127.0.0.1 --insecure` returned `HTTP/1.1 200 OK` with the `Server:` header showing only `nginx`, no version number. These are local checks only; no external exposure test was performed.

## Screenshots

4 selected screenshots: service/port validation (ss, curl, nmap), UFW firewall status, nginx virtual host configuration and self-signed certificate generation (extracted from the original project document and sanitized; subset of the full 13-screenshot set).

---

# 09 - Securizarea unui server web cu Nginx pe Linux

## Obiectiv

Configurarea si securizarea (hardening) unui server web pe Kali Linux, aplicand principiul privilegiilor minime si reducerea informatiilor oferite unui atacator. Tema de curs din materialele mele de studiu.

## Ce am facut

1. **Hardening global Nginx** (`/etc/nginx/nginx.conf`): am ascuns versiunea exacta din headerele HTTP (`server_tokens off;`), am acceptat doar protocoale moderne (`ssl_protocols TLSv1.2 TLSv1.3;`) si am impus cifrii cei mai siguri ai serverului (`ssl_prefer_server_ciphers on;`).
2. **HTTPS cu certificat self-signed**: am generat o cheie privata RSA de 2048 biti si un certificat valabil un an cu `openssl`, apoi am configurat virtual host-ul cu redirect permanent 301 de pe portul 80 (HTTP) pe 443 (HTTPS).
3. **Firewall la nivel de retea (ufw)**: blocare implicita a tuturor conexiunilor care intra, cu reguli explicite doar pentru SSH (22), HTTP (80) si HTTPS (443).
4. **Validare pe localhost**: `ss -tulpn` a aratat porturile pe care se asculta local (Nginx pe 80/443), iar `curl -I https://127.0.0.1 --insecure` a returnat `HTTP/1.1 200 OK` cu header-ul `Server: nginx` fara versiune. Sunt verificari strict locale; nu s-a facut niciun test de expunere externa.

## Capturi

4 capturi selectate: validarea serviciilor si porturilor (ss, curl, nmap), statusul firewall-ului UFW, configuratia virtual host nginx si generarea certificatului self-signed (extrase din documentul original al proiectului si sanitizate; submultime din setul complet de 13 capturi).
