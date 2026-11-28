# 02 - SIEM with Wazuh

Course lab, completed 9 November 2026.

## Objective

Work with a real SIEM: read centralized logs, investigate brute-force alerts, and use the vulnerability detector on monitored agents.

## Environment and tools

- Wazuh manager with Linux agents (cloud lab VMs provided by the course)
- Wazuh dashboard (Events, MITRE ATT&CK, Vulnerability Detection modules)

## What I did

1. Explored the Events view and filtered by agent and rule.
2. Investigated SSH authentication alerts: failed PAM logins, sshd authentication failures, attempts to log in with non-existent users, mapped to MITRE ATT&CK T1110 (Brute Force) under Credential Access and Lateral Movement tactics.
3. Reviewed agent events over 24 hours to see alert volume and patterns.
4. Used the Vulnerability Detection module: listed CVEs found on the monitored agents with severity (critical, high, medium) and status, mostly kernel package vulnerabilities on Ubuntu.

## What I learned

- How a SIEM correlates raw logs into alerts with rule IDs, levels and MITRE mapping.
- What SSH brute force looks like from the defender side: repeated authentication failures and invalid users.
- Vulnerability management starts with visibility: the detector turns installed packages into a prioritized CVE list.

## Screenshots

- `7-01-wazuh-dashboard.png` - events dashboard with SSH alert timeline
- `8-02-wazuh-vulnerability-detection.png` - vulnerability detection overview
- `5-03-wazuh-agent-events.png` - per-agent event list with rule details
- `1-04-wazuh-vulnerabilities.png` - CVE list with severity and status

---

# 02 - SIEM cu Wazuh

Laborator de curs, finalizat pe 9 noiembrie 2026.

## Obiectiv

Lucrul cu un SIEM real: citirea logurilor centralizate, investigarea alertelor de brute force si folosirea detectorului de vulnerabilitati pe agentii monitorizati.

## Mediu si unelte

- Manager Wazuh cu agenti Linux (masini virtuale cloud furnizate de curs)
- Dashboard Wazuh (modulele Events, MITRE ATT&CK, Vulnerability Detection)

## Ce am facut

1. Am explorat vizualizarea Events si am filtrat dupa agent si regula.
2. Am investigat alerte de autentificare SSH: logari PAM esuate, esecuri de autentificare sshd, incercari de logare cu utilizatori inexistenti, mapate pe MITRE ATT&CK T1110 (Brute Force).
3. Am analizat evenimentele unui agent pe 24 de ore pentru volumul si tiparele de alerte.
4. Am folosit modulul Vulnerability Detection: lista de CVE-uri gasite pe agenti, cu severitate si status, in principal vulnerabilitati de kernel pe Ubuntu.

## Ce am invatat

- Cum coreleaza un SIEM logurile brute in alerte cu ID-uri de regula, niveluri si mapare MITRE.
- Cum arata un brute force SSH din perspectiva apararii.
- Gestionarea vulnerabilitatilor incepe cu vizibilitatea: detectorul transforma pachetele instalate intr-o lista de CVE-uri prioritizata.
