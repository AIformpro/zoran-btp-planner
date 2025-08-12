# planificateur zoran-btp

Outil de **planification intelligente de chantiers** intégrant contraintes de sécurité, d’écologie et d’optimisation mimétique, avec simulateur coûts/risques basé sur l’écosystème **Zoran / QuantaGlottal©®**.

---

## 🎯 Objectifs
- Planifier un chantier en respectant **sécurité** et **écologie**.
- Intégrer contraintes réglementaires (BTP, environnement).
- Simuler coûts, risques et délais.
- Générer tableaux de bord et rapports exploitables.

---

## 📦 Composants
- **core.py** : moteur de planification (algorithmes + règles).
- **constraints/** : règles sécurité, écologie, légales.
- **simulator.py** : calculateur coûts/risques/délais.
- **io/** : import/export formats standards (CSV, JSON, Excel).
- **dashboards/** : scripts génération de rapports.

---

## ⚡ Exemple d’utilisation
```python
from zoran_btp_planner import Planner

planner = Planner()
planner.add_task("Fondations", duration=15, cost=12000, risk="medium")
planner.apply_constraints(security=True, ecology=True)
report = planner.simulate()
planner.export_report(report, "rapport_btp.json")


---

📂 Structure suggérée

src/zoran_btp_planner/
    __init__.py
    core.py
    constraints.py
    simulator.py
    io.py
    dashboards.py
tests/
    test_core.py
    test_constraints.py
README.md
LICENSE


---

🧪 Tests

pytest -q


---

🔐 Éthique & Sécurité

Principe vivant > humain appliqué aux décisions automatiques.

Évaluation de l’impact écologique pour chaque scénario.

Historisation des décisions et des compromis.



---

📜 Licence

MIT — voir LICENSE.


---

Auteur : Frédéric Tabary — Institut IA
Contact : 0645605023 — Canada, Montréal, France
INSTITUT🦋 IA INC., 7100-380, rue Saint-Antoine Ouest, Montréal (Québec) H2Y 3X7.# zoran-btp-planner
Planification chantier; contraintes sécurité/écologie; simulateur coûts/risques.
