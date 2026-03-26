# Domaine 3 — Incident Response

**Poids examen : 20%**

---

## Sous-domaines couverts

### 3.1 — Cycle de vie de la réponse aux incidents

```
1. Préparation       → politiques, playbooks, outils, équipe CSIRT
2. Détection         → alertes SIEM, EDR, logs, utilisateurs
3. Analyse           → triage, qualification, classification
4. Containment       → isolement réseau, blocage comptes
5. Éradication       → suppression malware, correction failles
6. Récupération      → restauration services, surveillance renforcée
7. Leçons apprises   → rapport post-incident, améliorations
```

### 3.2 — MITRE ATT&CK Framework
- **Tactiques** (le "pourquoi") : 14 tactiques (Reconnaissance → Impact)
- **Techniques** (le "comment") : ~200 techniques
- **Procédures** (le "avec quoi") : implémentations spécifiques par groupe APT
- **Utilisation** : mapper un incident, détecter des TTP, threat hunting

#### Les 14 tactiques MITRE ATT&CK

| # | Tactique | Description |
|---|----------|-------------|
| TA0043 | Reconnaissance | Collecte d'infos sur la cible |
| TA0042 | Resource Development | Acquisition de ressources |
| TA0001 | Initial Access | Premier accès au réseau |
| TA0002 | Execution | Exécution de code malveillant |
| TA0003 | Persistence | Maintien de l'accès |
| TA0004 | Privilege Escalation | Élévation de privilèges |
| TA0005 | Defense Evasion | Contournement des défenses |
| TA0006 | Credential Access | Vol de credentials |
| TA0007 | Discovery | Reconnaissance interne |
| TA0008 | Lateral Movement | Déplacement latéral |
| TA0009 | Collection | Collecte de données |
| TA0010 | Exfiltration | Exfiltration des données |
| TA0011 | Command and Control | C2 — communication avec l'attaquant |
| TA0040 | Impact | Destruction, chiffrement, perturbation |

### 3.3 — Forensics de base
- **Chaîne de custody** : documentation de chaque manipulation de preuve
- **Ordre de volatilité** : RAM → cache → disque → logs distants
- **Acquisition** : image disque (dd, FTK Imager), dump mémoire (Volatility)
- **Analyse** : timeline, artefacts Windows (prefetch, registry, MFT)

### 3.4 — Types d'incidents courants

| Type | Indicateurs clés | Réponse |
|------|-----------------|---------|
| Ransomware | Chiffrement fichiers, note rançon | Isolement immédiat, restore backup |
| Phishing | Email suspect, credential harvesting | Reset credentials, blocage expéditeur |
| Insider threat | Accès anormal, exfiltration | Surveillance, révocation accès |
| DDoS | Saturation bande passante | Scrubbing, blocage IP, CDN |
| APT | Persistence longue durée, lateral movement | Hunt MITRE, forensics complet |

### 3.5 — Playbooks et runbooks
- **Playbook** : procédure de haut niveau par type d'incident
- **Runbook** : procédure détaillée étape par étape (opérationnelle)
- **SOAR** : automatisation de la réponse aux incidents

---

## Commandes forensics utiles

```bash
# Dump mémoire Linux
sudo dd if=/dev/mem of=/tmp/memory.dump bs=1M

# Volatility — analyse mémoire
volatility -f memory.dump imageinfo
volatility -f memory.dump --profile=Win10x64 pslist
volatility -f memory.dump --profile=Win10x64 netscan

# Timeline Linux
find / -newer /tmp/reference_file -ls 2>/dev/null

# Artefacts Windows (PowerShell)
Get-ChildItem "C:\Windows\Prefetch" | Sort LastWriteTime -Descending
reg query HKCU\Software\Microsoft\Windows\CurrentVersion\Run
```

---

## Notes & labs

- `notes/` — tes notes de cours par sous-domaine
- `labs/` — scénarios IR réalisés, write-ups, mapping MITRE ATT&CK
