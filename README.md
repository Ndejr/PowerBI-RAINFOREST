#  RAINFOREST – Analyse Décisionnelle & Pilotage des Ventes

> **Projet Business Intelligence** visant à concevoir un outil de pilotage pour un distributeur de fleurs et de plantes, afin de comprendre une baisse d'activité et d'optimiser le catalogue produit.

---

##  Aperçu des Tableaux de Bord

### 1. Indicateurs Globaux & KPIs
*Analyse globale de l'activité, suivi de l'objectif mensuel de 8 500 € et fiches d'identité (meilleurs clients, produits phares).*
![KPIs](./screenshots/kpi_dashboard.png)

### 2. Analyse des Ventes et Top Performances
*Classements dynamiques (Top 10 Clients/Produits, Top 5 Familles, Top 3 Couleurs) filtrables par pays et analyse géographique.*
![Ventes et CA](./screenshots/ventes_ca.png)

### 3. Analyse des Variations (Gestion de Crise)
*Focus sur la chute libre du CA au dernier trimestre et identification des 5 produits à retirer d'urgence du catalogue.*
![Variation CA](./screenshots/variation_evolution.png)

### 4. Analyse de Pareto (80/20)
*Évaluation de la dépendance de l'entreprise vis-à-vis de ses clients majeurs pour orienter la stratégie de diversification.*
![Pareto](./screenshots/pareto_analysis.png)

---

##  Problématiques Métier Résolues

*   **Suivi des Objectifs :** Évaluation de l'atteinte du palier des 8 500 € sur les derniers mois et trimestres.
*   **Aide à la Décision (Rationalisation) :** Identification précise des 5 références responsables de la baisse historique du CA pour nettoyage du catalogue.
*   **Gestion du Risque (Pareto) :** Analyse de la concentration du CA sur le portefeuille client pour mesurer le risque de dépendance.

##  Compétences Techniques Démontrées

*   **Modélisation en Étoile :** Structuration des tables de faits (ventes) et de dimensions (clients, produits, géographie, calendrier).
*   **Formules DAX Avancées :**
    *   Indicateurs temporels (Time Intelligence) pour comparer les variations d'un trimestre sur l'autre ($YTD$, $QoQ$).
    *   Calculs cumulés et dynamiques pour la courbe de Pareto.
    *   KPIs conditionnels pour l'atteinte des objectifs.
*   **Power Query (ETL) :** Nettoyage des données, typage, gestion des valeurs manquantes et préparation des axes d'analyse.
*   **Storytelling & UX :** Conception d'un rapport fluide, respectant une charte graphique épurée et facilitant la lecture pour les décideurs.