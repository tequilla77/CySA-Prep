# Domaine 1 — Security Operations

**Poids examen : 33% — le domaine le plus important**

---

## Sous-domaines couverts

### 1.1 — Architecture et concepts système/réseau
- Modèles OSI et TCP/IP
- Protocoles clés : DNS, HTTP/S, SMTP, SSH, RDP, SMB
- Composants réseau : firewall, IDS/IPS, proxy, WAF, NAC
- Segmentation réseau : DMZ, VLANs, Zero Trust
- PKI, certificats TLS, chiffrement

### 1.2 — Threat Intelligence
- Types : stratégique, tactique, opérationnelle, technique
- IOC (Indicateurs de Compromission) : IP, domaines, hash, user-agents
- IOA (Indicateurs d'Attaque) : comportements suspects
- Sources : OSINT, ISAC, VirusTotal, Shodan
- Formats : STIX, TAXII, MISP

### 1.3 — Threat Hunting
- Méthodologie : hypothèse → collecte → analyse → pivot
- Outils : EDR, SIEM, threat intel platforms
- Techniques : analyse comportementale, détection d'anomalies

### 1.4 — Analyse de logs
- Types de logs : système, réseau, applicatif, sécurité
- SIEM : corrélation, règles, alertes, dashboards
- Outils : Splunk, ELK (Elasticsearch + Logstash + Kibana), Wazuh
- Analyse de Windows Event Logs (IDs importants)

### 1.5 — Analyse de trafic réseau
- Outils : Wireshark, tcpdump, NetFlow, Zeek
- Détecter : scans, exfiltration, C2, lateral movement
- Analyse de PCAP

### 1.6 — Analyse de malwares
- Analyse statique : strings, hashes, imports, YARA
- Analyse dynamique : sandbox (Any.run, Cuckoo)
- Types : trojan, ransomware, rootkit, RAT, wiper

### 1.7 — Analyse d'emails
- En-têtes email : SPF, DKIM, DMARC
- Phishing : spear phishing, whaling, BEC
- Analyse de pièces jointes et liens suspects

---

## Commandes utiles à mémoriser

```bash
# Analyse réseau
tcpdump -i eth0 -w capture.pcap
wireshark capture.pcap
netstat -an | grep LISTEN
ss -tulnp

# Logs Windows (PowerShell)
Get-EventLog -LogName Security -Newest 100
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625}  # Échecs de connexion

# Logs Linux
tail -f /var/log/auth.log
grep "Failed password" /var/log/auth.log
journalctl -u sshd --since "1 hour ago"
```

## Windows Event IDs importants

| Event ID | Signification |
|----------|--------------|
| 4624 | Connexion réussie |
| 4625 | Échec de connexion |
| 4648 | Connexion avec credentials explicites |
| 4688 | Création de processus |
| 4698 | Tâche planifiée créée |
| 4720 | Compte utilisateur créé |
| 7045 | Nouveau service installé |

---

## Notes & labs

- `notes/` — tes notes de cours par sous-domaine
- `labs/` — write-ups de tes labs pratiques
