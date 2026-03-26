# Flashcards — Acronymes et concepts clés CySA+

> Révise ces définitions jusqu'à les connaître par cœur. Ce sont les pièges récurrents de l'examen.

---

## Acronymes incontournables

| Acronyme | Définition |
|----------|-----------|
| **APT** | Advanced Persistent Threat — attaquant sophistiqué, longue durée |
| **SIEM** | Security Information and Event Management |
| **SOAR** | Security Orchestration, Automation and Response |
| **EDR** | Endpoint Detection and Response |
| **XDR** | Extended Detection and Response |
| **MDR** | Managed Detection and Response |
| **IOC** | Indicator of Compromise |
| **IOA** | Indicator of Attack |
| **TTP** | Tactics, Techniques and Procedures |
| **CTI** | Cyber Threat Intelligence |
| **CVE** | Common Vulnerabilities and Exposures |
| **CVSS** | Common Vulnerability Scoring System |
| **CWE** | Common Weakness Enumeration |
| **NVD** | National Vulnerability Database |
| **EPSS** | Exploit Prediction Scoring System |
| **OSINT** | Open Source Intelligence |
| **BEC** | Business Email Compromise |
| **MFA** | Multi-Factor Authentication |
| **RBAC** | Role-Based Access Control |
| **PAM** | Privileged Access Management |
| **PKI** | Public Key Infrastructure |
| **TLS** | Transport Layer Security |
| **IDS** | Intrusion Detection System |
| **IPS** | Intrusion Prevention System |
| **WAF** | Web Application Firewall |
| **NAC** | Network Access Control |
| **DLP** | Data Loss Prevention |
| **CASB** | Cloud Access Security Broker |
| **CSIRT** | Computer Security Incident Response Team |
| **SOC** | Security Operations Center |
| **MTTD** | Mean Time To Detect |
| **MTTR** | Mean Time To Respond |
| **MTTC** | Mean Time To Contain |
| **RCA** | Root Cause Analysis |
| **SLA** | Service Level Agreement |
| **SLO** | Service Level Objective |
| **OIV** | Opérateur d'Importance Vitale (France) |
| **OSE** | Opérateur de Services Essentiels (NIS2) |
| **STIX** | Structured Threat Information eXpression |
| **TAXII** | Trusted Automated eXchange of Intelligence Information |
| **YARA** | Yet Another Ridiculous Acronym — règles de détection malware |

---

## Concepts clés à maîtriser

### NIST CSF — 5 fonctions
1. **Identify** — inventaire des assets, évaluation des risques
2. **Protect** — contrôles de sécurité, formation
3. **Detect** — surveillance, détection des anomalies
4. **Respond** — réponse aux incidents, communication
5. **Recover** — restauration, amélioration continue

### Cycle de vie IR — 7 étapes
1. Préparation
2. Détection & Analyse
3. Containment
4. Éradication
5. Récupération
6. Post-incident (leçons apprises)

### CVSS — Scores de criticité
- 0.0 → Aucune
- 0.1-3.9 → Faible
- 4.0-6.9 → Moyenne
- 7.0-8.9 → Haute
- 9.0-10.0 → Critique

### Types d'analyse malware
- **Statique** : sans exécuter le fichier (strings, hashes, imports)
- **Dynamique** : en exécutant dans un sandbox (comportement réseau, fichiers créés)

### Ordre de volatilité (forensics)
1. Registres CPU / cache
2. Mémoire RAM
3. Trafic réseau actif
4. Disque dur
5. Logs distants / backups

---

## Pièges fréquents à l'examen

- **CVE ≠ CVSS** : CVE = identifiant de la vulnérabilité / CVSS = score de criticité
- **IDS détecte, IPS bloque** : retenir la différence passive/active
- **Containment ≠ Éradication** : containment = limiter la propagation / éradication = supprimer la cause
- **MTTD vs MTTR** : Detect = quand on voit l'incident / Respond = quand on agit
- **Pentest ≠ Vulnerability Scan** : pentest = exploitation réelle / scan = identification passive
