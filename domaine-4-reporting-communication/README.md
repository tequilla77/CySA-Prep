# Domaine 4 — Reporting & Communication

**Poids examen : 17%**

---

## Sous-domaines couverts

### 4.1 — Rapports de vulnérabilités

Structure d'un bon rapport :
1. **Résumé exécutif** — pour les décideurs (non technique)
2. **Périmètre** — systèmes scannés, date, méthode
3. **Résultats** — vulnérabilités par criticité avec CVSS
4. **Recommandations** — actions correctives priorisées
5. **Annexes** — détails techniques, preuves

### 4.2 — Rapports d'incidents

Structure d'un rapport post-incident :
1. **Résumé** — type d'incident, date, durée, impact
2. **Chronologie** — timeline détaillée (détection → clôture)
3. **Cause racine** — root cause analysis
4. **Impact** — systèmes affectés, données compromises, coût
5. **Actions menées** — containment, éradication, récupération
6. **Leçons apprises** — améliorations recommandées

### 4.3 — Frameworks de conformité

| Framework | Domaine | Usage |
|-----------|---------|-------|
| **NIST CSF** | Général | 5 fonctions : Identify, Protect, Detect, Respond, Recover |
| **ISO 27001** | SMSI | Certification internationale sécurité SI |
| **SOC 2** | Cloud/SaaS | Trust Service Criteria (confidentialité, dispo, intégrité) |
| **PCI-DSS** | Paiement | Sécurité des données carte bancaire |
| **HIPAA** | Santé (US) | Protection données de santé |
| **RGPD** | Europe | Protection données personnelles |
| **CMMC** | Défense (US) | Cybersecurity Maturity Model Certification |

### 4.4 — Métriques de sécurité

| Métrique | Signification | Objectif |
|----------|--------------|---------|
| **MTTD** | Mean Time To Detect | Temps moyen de détection d'un incident |
| **MTTR** | Mean Time To Respond | Temps moyen de réponse |
| **MTTC** | Mean Time To Contain | Temps moyen de containment |
| **MTTE** | Mean Time To Eliminate | Temps moyen d'éradication |
| **Patch compliance rate** | % systèmes patchés dans les délais | > 95% |
| **Vuln remediation rate** | % vulnérabilités critiques corrigées | > 90% sous 30j |

### 4.5 — Communication en situation de crise
- **Escalade** : qui prévenir, dans quel ordre, avec quel niveau de détail
- **Communication interne** : RSSI, DSI, direction, équipes métier
- **Communication externe** : clients, régulateurs (CNIL, ANSSI), médias
- **Obligations légales** : notification CNIL sous 72h (RGPD), ANSSI pour OIV/OSE

### 4.6 — Cadre légal et réglementaire (France/Europe)
- **RGPD** : notification de violation de données sous 72h à la CNIL
- **Directive NIS2** : obligations renforcées pour opérateurs essentiels
- **OIV / OSE** : Opérateurs d'Importance Vitale / Opérateurs de Services Essentiels
- **LPM** : Loi de Programmation Militaire — sécurité systèmes critiques

---

## Notes

- `notes/` — tes notes de cours, résumés frameworks, métriques
