# Energy-Consumption-BI

##  Description du projet
Ce projet de **Business Intelligence (BI)** vise à **analyser et valoriser la consommation d’énergies renouvelables** aux États-Unis sur la période **1973–2024**.

À l’aide de **Tableau**, nous avons construit un modèle décisionnel et des tableaux de bord interactifs permettant de suivre l’évolution des différentes sources d’énergie (solaire, éolienne, biomasse, etc.) et d’en dégager les tendances clés.

---

##  Données utilisées
**Source :** *U.S. Monthly Renewable Energy Consumption by Source and Sector (Kaggle)*  
**Taille du dataset :** 624 lignes × 17 colonnes  

### Variables principales :
- **Temporelles :** `Year`, `Month`  
- **Catégorielle :** `Sector` (Commercial, Électricité, Industriel, Résidentiel, Transport)
- **Mesures énergétiques :**
  - Hydroelectric Power  
  - Solar Energy  
  - Wind Energy  
  - Geothermal Energy  
  - Biomass & Biofuels (Wood, Waste, Biodiesel, Renewable Diesel, etc.)

---

##  Modélisation BI (Star Schema)
Le modèle en étoile facilite les analyses rapides et la navigation :

- **Table de faits :** `FactEnergyConsumption`  
  Contient les mesures quantitatives (valeurs d’énergie consommée en GWh).

- **Tables de dimensions :**
  - `Sectors`
  - `EnergySources`
  - `Time`

---

##  Indicateurs clés (KPIs)
| KPI | Définition | Formule | Fréquence |
|------|-------------|----------|------------|
| Total Renewable Energy | Consommation totale d’énergie renouvelable | `SUM([Total Renewable Energy])` | Mensuelle / Annuelle |
| Solar Energy Share (%) | Part de l’énergie solaire | `SUM([Solar Energy]) / SUM([Total Renewable Energy]) * 100` | Mensuelle / Annuelle |
| Wind Energy Growth Rate (%) | Taux de croissance annuel de l’énergie éolienne | `(SUM - LOOKUP(SUM, -1)) / LOOKUP(SUM, -1) * 100` | Annuelle |
| Total Bioenergy | Somme des énergies de biomasse et biodiesel | `SUM([Biodiesel]) + SUM([Biomass Energy]) + SUM([Waste Energy])` | Mensuelle / Annuelle |
| Hydroelectric Power Share (%) | Part de l’énergie hydroélectrique | `SUM([Hydroelectric Power]) / SUM([Total Renewable Energy]) * 100` | Mensuelle / Annuelle |

---

##  Objectifs analytiques
- Identifier la **part des énergies renouvelables** dans la consommation totale.
- Suivre l’**évolution par source** (solaire, biomasse, etc.).
- Détecter les **tendances saisonnières et régionales**.
- Fournir une **visualisation claire et interactive** des données énergétiques.

---

## Outils et méthodes
- **Tableau** → Création du modèle BI et des dashboards.
- **Power BI** *(optionnel)* → Comparaison de visualisations.
- **Trello / Notion** → Gestion agile des tâches.
- **Teams** → Communication et coordination de l’équipe.
- **Méthodologie Scrum** → Organisation en sprints courts.

---

##  Contenu du dépôt
- `tableaubi.twbx` : fichier Tableau principal contenant le modèle et les dashboards.
- `1_presentation_bi.pdf` : présentation de l’équipe et de l’organisation agile.
- `2_presentation_bi.pdf` : présentation technique, schéma en étoile et KPI.
- *(optionnel)* `data/` : dossier contenant le dataset utilisé.

---

##  Dashboards Tableau
Les tableaux de bord incluent :
- **Évolution temporelle** de la consommation énergétique.
- **Comparaison par secteur et source d’énergie.**
- **Heatmaps saisonnières.**
- **Classement des secteurs selon la consommation.**

---

##  Résultats attendus
- Visualisation claire de la transition énergétique américaine.
- Identification des sources d’énergie les plus dynamiques.
- Suivi de la part croissante des énergies renouvelables.

---

##  Licence
Projet académique – utilisation à des fins éducatives uniquement.



