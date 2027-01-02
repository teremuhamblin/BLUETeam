###### docs/ threat_hunting.md >> markdown 
# 🎯 Threat Hunting
>BlueTeam 
- SOC‑N5

La chasse aux menaces est proactive et orientée hypothèses.

---

# 🧠 Méthodologie

1. Définir une hypothèse
2. Collecter les données
3. Exécuter les queries
4. Analyser les résultats
5. Documenter
6. Améliorer la détection

---

# 🛰️ Sources de données

- SIEM
- EDR
- DNS logs
- Proxy logs
- CTI (IOC, TTP)

---

# 🔍 Types de Hunts

- Persistence Hunt
- Lateral Movement Hunt
- Credential Access Hunt
- C2 Beaconing Hunt
- Cloud Hunt (Azure / AWS)

---

# 🧰 Outils

- KQL (Sentinel)
- SPL (Splunk)
- Sigma
- YARA
- Python


## Gabarit d'hypothèse

- **Hypothèse** : comportement recherché et contexte qui le rend plausible.
- **Sources** : journaux interrogés et période couverte.
- **Résultat attendu** : signal qui confirmerait ou infirmerait l'hypothèse.
- **Conclusion** : confirmée, infirmée ou indéterminée, avec la détection créée le cas échéant.

Consigner aussi les chasses sans résultat : elles documentent la couverture réelle des sources.
