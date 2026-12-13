# RAINFOREST, pilotage des ventes avec Power BI

Analyse des ventes d'un distributeur de fleurs et de plantes, sur 2024 et 2025.

## Question métier
Où se concentre le chiffre d'affaires et comment évolue-t-il face aux objectifs ?

## Chiffres clés
- 206 380 € de chiffre d'affaires
- 164 clients, 70 produits, 9 pays
- Dernier mois : 7 687 € pour un objectif de 8 500 € (-9,56 %)
- Dernier trimestre : 26 602 € pour un objectif de 25 500 € (+4,32 %)

## Indicateurs et KPI
![Indicateurs](./screenshots/kpi_dashboard.png)

## Ventes
![Ventes](./screenshots/ventes_ca.png)

## Évolution trimestrielle
![Variation](./screenshots/variation_evolution.png)

## Analyse de Pareto
70 clients sur 164 (42,7 %) génèrent 80 % du chiffre d'affaires. Avec une répartition 80/20, environ 33 clients suffiraient. La dépendance envers un petit groupe de clients reste donc limitée. Le premier client pèse environ 5 % du chiffre d'affaires (10 425 €).

Le graphique montre les premiers clients par chiffre d'affaires. Le seuil de 80 % est atteint au 70e client.

![Pareto](./screenshots/pareto_analysis.png)

## Contrôle qualité
Les clients sont comptés par identifiant et non par nom, pour éviter de fusionner des fiches distinctes.

## Outils
Power BI, Power Query, DAX.

## Auteur
Bosco Junior NZONDA, [portfolio](https://ndejr.github.io/portfolio/)
