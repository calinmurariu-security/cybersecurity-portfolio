# 04 - Password Attacks and Defense

## Objective

Run brute-force and dictionary attacks against lab services, observe them from the server side, then configure a defense that stops them.

## Environment and tools

- Kali Linux attacker VM and a Linux Mint target VM on an isolated 192.168.1.0/24 segment
- THC Hydra with password wordlists
- SSH, FTP, Apache HTTP Basic and a local WordPress instance as targets
- journalctl for server-side log analysis, Fail2ban for defense

## What I did

1. Installed and configured Hydra on Kali; tested authentication against four services on the target: SSH, FTP, an Apache page protected with HTTP Basic, and the WordPress login form.
2. Used advanced Hydra options: task count, timeout, stop after first match, saving results to a file, proxy configuration.
3. Monitored the SSH logs on the target with journalctl and observed the pattern of a dictionary attack: repeated failed logins from the Kali IP followed by the successful one.
4. Evaluated password strength with a wordlist mixing simple and complex passwords; default and well-known passwords were found immediately.
5. Installed and configured Fail2ban on the target to detect failed SSH logins; in the test it banned the attacker IP after 5 failed attempts.

## What I learned

- Weak and default passwords fall in seconds with even a tiny wordlist.
- From the defender side, brute force is loud and easy to detect if anyone looks at the logs.
- Fail2ban turns log patterns into automatic blocking; rate limiting and lockout policies do the same at the application layer.

## Screenshots

- `16-01-hydra-ssh-ftp.png` - Hydra attack on SSH and FTP
- `6-02-hydra-verbose.png` - verbose mode with per-attempt output (password values blurred)
- `7-03-hydra-proxy-config.png` - configuring a Hydra proxy (advanced options)
- `17-04-wordpress-lab-setup.png` - local WordPress lab target

---

# 04 - Atacuri pe parole si aparare

## Obiectiv

Rularea de atacuri brute force si dictionary pe servicii de laborator, observarea lor din partea serverului si configurarea unei aparari care le opreste.

## Mediu si unelte

- Masina atacator Kali Linux si o masina tinta Linux Mint intr-un segment izolat 192.168.1.0/24
- THC Hydra cu liste de parole
- SSH, FTP, Apache HTTP Basic si o instanta locala de WordPress ca tinte
- journalctl pentru analiza logurilor pe server, Fail2ban pentru aparare

## Ce am facut

1. Am instalat si configurat Hydra pe Kali; am testat autentificarea pe patru servicii ale tintei: SSH, FTP, o pagina Apache protejata cu HTTP Basic si formularul de login WordPress.
2. Am folosit optiuni avansate Hydra: numarul de task-uri, timeout, oprire dupa primul rezultat, salvarea rezultatelor in fisier, configurarea unui proxy.
3. Am monitorizat logurile SSH de pe tinta cu journalctl si am observat tiparul unui dictionary attack: logari esuate repetate de la IP-ul Kali, urmate de cea reusita.
4. Am evaluat rezistenta parolelor cu o lista mixta de parole simple si complexe; parolele implicite sau cunoscute au fost gasite imediat.
5. Am instalat si configurat Fail2ban pe tinta pentru a detecta logarile SSH esuate; in test a banat IP-ul atacatorului dupa 5 incercari esuate.

## Ce am invatat

- Parolele slabe si implicite cad in secunde chiar si cu o lista mica.
- Din partea apararii, brute force-ul este zgomotos si usor de detectat daca cineva se uita in loguri.
- Fail2ban transforma tiparele din loguri in blocari automate; limitarea ratei si blocarea contului fac acelasi lucru la nivel de aplicatie.
