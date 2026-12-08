<div align="center">
  <img src="logo.png" alt="Logo Suivi de Consommation" width="100"/>
  <h1>Rapport de Projet — Suivi et Analyse de Consommation<br><center>(Eau & Électricité)</h1>
  <p><b>Modélisation hybride, analyse exploratoire et application web interactive pour les ménages tunisiens (SONEDE & STEG)</b></p>
</div>

---

## 1. Introduction et Contexte du Projet

La maîtrise des dépenses énergétiques et hydriques représente un enjeu majeur pour les ménages tunisiens face à la tarification progressive de l'eau et de l'électricité. Ce projet vise à concevoir une application intelligente capable d'accompagner l'utilisateur dans le suivi de ses relevés de compteurs (**SONEDE** pour l'eau et **STEG** pour l'électricité) à travers quatre fonctionnalités clés :

1. **Projection et estimation financière :** prévoir la consommation et le montant de la facture sur la période de facturation en cours, accompagnés d'une fourchette de confiance.
2. **Analyse comparative par profil :** situer la consommation du foyer par rapport à des ménages aux caractéristiques similaires (gouvernorat, taille du foyer, superficie du logement).
3. **Détection précoce d'anomalies :** identifier automatiquement les surconsommations inhabituelles (fuites d'eau, pics saisonniers ou appareils défectueux) et générer des alertes explicites.
4. **Pilotage budgétaire :** évaluer le respect d'un budget maximal fixé par l'utilisateur et calculer l'effort de réduction mensuel nécessaire en cas de dépassement.

---

## 2. Sources et Préparation des Données

L'architecture des données repose sur l'articulation de trois sources complémentaires :

### 2.1. Jeu de données historique (`dataset_regenere.xlsx`)
Issu du nettoyage et de la régénération du jeu brut (`Dataset_Facture.zip` via le script `regenerer_dataset.py`), ce fichier constitue le socle d'apprentissage et d'analyse exploratoire. Il regroupe **1 028 relevés historiques** répartis de manière asymétrique entre deux ressources :
* **Eau (SONEDE) :** 965 relevés (93,9 % du jeu), offrant une base solide pour la modélisation statistique et l'analyse régionale.
* **Électricité (STEG) :** 63 relevés (6,1 % du jeu), nécessitant des modèles simples et régularisés pour éviter le surapprentissage.
* **Couverture géographique :** trois gouvernorats sont représentés (*Ariana*, *Nabeul* et *Sousse*), avec des variables décrivant la période de facturation (`date_debut`, `date_fin`, `nb_mois`), les caractéristiques du foyer (`nb_personnes_est`, `superficie_m2_est`), le volume consommé (`conso_mensuelle`) et le montant facturé (`montant_facture_dt`).

### 2.2. Barème tarifaire officiel de la SONEDE (arrêté de mars 2024)
Contrairement à une tarification linéaire classique, la SONEDE applique un **barème progressif par tranches de volume trimestriel** où le tarif unitaire de la tranche atteinte s'applique à la totalité du volume consommé sur le trimestre (de `0,200 DT/m³` jusqu'à `20 m³`, puis `0,740`, `1,040`, `1,490`, `1,770` et `2,310 DT/m³` au-delà de `150 m³`). Cette grille réglementaire est intégrée directement dans le moteur de calcul (`fonctions.py`).

### 2.3. Historique dynamique des saisies (`foyers_saisis.csv`)
Lors de l'utilisation de l'interface web (`app.py`), le module `collecte.py` enregistre chaque analyse dans un fichier CSV local. Cette source évolutive permet de tracer l'historique mensuel d'un même foyer et de détecter les ruptures brusques d'une période à l'autre.

### 2.4. Pipeline de nettoyage et contrôle qualité (`donnees.py`)
L'audit exploratoire (`etape2_analyse.py`) ayant révélé plusieurs anomalies dans les relevés bruts, un pipeline de prétraitement automatique a été mis en place :
* **Harmonisation et filtrage temporel :** standardisation des dates et des séparateurs décimaux, suppression des 22 lignes comportant des dates futures (jusqu'en 2028) et des 20 relevés à consommation nulle ou négative.
* **Élimination des valeurs aberrantes par méthode IQR :** calcul du prix unitaire ($\text{montant} / \text{volume}$) et exclusion des factures situées hors de l'intervalle $[Q_1 - 1{,}5 \times \text{IQR}\;;\; Q_3 + 1{,}5 \times \text{IQR}]$. Cette étape écarte les erreurs de saisie manifestes (comme des factures avoisinant `980 DT` pour `65 m³`) avant l'entraînement des modèles.

<div align="center">
  <img src="tableau_de_bord_etape2.png" alt="Tableau de bord Analyse Exploratoire" width="850"/>
  <p><i>Figure 1 : Synthèse de l'analyse exploratoire (distributions asymétriques, comparaison par profil et matrice de corrélation de Spearman).</i></p>
</div>

---

## 3. Techniques Utilisées

Le système combine des méthodes statistiques, d'apprentissage automatique et d'optimisation numérique réparties dans les modules `donnees.py`, `etape2_analyse.py` et `fonctions.py` :

1. **Analyse statistique non paramétrique (`etape2_analyse.py`) :** utilisation de la médiane, de l'écart interquartile et de la **corrélation de Spearman** (préférée à Pearson en raison de la forte asymétrie des consommations, avec un coefficient de variation proche de 98 % pour l'eau).
2. **Projection et estimation de facture avec intervalle de confiance (`fonction1`) :** extrapolation linéaire de la consommation sur la durée de facturation (`nb_mois`), estimation du coût et calcul d'une marge d'incertitude symétrique basée sur le **60ᵉ percentile des résidus absolus** observés sur les relevés fiables. Le module simule également l'économie financière générée par une baisse de consommation de 10 % (et jusqu'à 50 % via le curseur interactif de `app.py`).
3. **Modélisation du profil de référence (`fonction2`) :** encodage catégoriel (*One-Hot Encoding*) du gouvernorat couplé au nombre de personnes et à la superficie pour prédire la consommation mensuelle normale d'un foyer comparable. Le ratio entre la consommation réelle et cette référence classe le foyer en quatre niveaux (*économe*, *normal*, *élevé*, *gros consommateur*).
4. **Détection d'anomalies et recherche budgétaire par dichotomie (`fonction2` & `fonction3`) :** croisement de seuils relatifs pour signaler les fuites potentielles et utilisation d'un algorithme de **recherche binaire (dichotomie)** en 40 itérations pour déterminer exactement le volume maximal consommable sous un budget fixé en dinars (DT).

---

## 4. Argumentation du Choix des Modèles et Évaluation

Chaque composant a été sélectionné après comparaison expérimentale entre plusieurs algorithmes, en privilégiant la précision sur données réelles, la robustesse face aux petits échantillons et l'interprétabilité pour l'utilisateur final.

### 4.1. Estimation de la facture (`fonction1`) : Modèle hybride vs Gradient Boosting
* **Approche testée et écartée :** un modèle `HistGradientBoostingRegressor` avec contrainte de monotonie a d'abord été évalué. En validation croisée, il affiche une erreur absolue moyenne (**MAE**) de **39,0 DT** (contre **44,0 DT** pour la médiane naïve) et un coefficient de détermination $R^2 = 0{,}21$. Cette performance limitée s'explique par la nature discontinue du tarif SONEDE (sauts brusques de prix unitaire au franchissement d'une tranche) et par l'absence des taxes fixes dans les variables explicatives.
* **Choix retenu :**
  * **Eau (SONEDE) :** intégration directe du **barème officiel 2024**, recalibré sur les factures récentes ($\ge$ avril 2024) par un facteur multiplicatif $k = 1{,}17$ (couvrant les redevances d'assainissement ONAS et la TVA) et une composante fixe de $21\text{ DT}$ (redevance compteur) :
    $$\text{Facture}_{\text{trim}} = 1{,}17 \times \text{Tarif}_{\text{SONEDE}}(V_{\text{trim}}) + 21$$
  * **Électricité (STEG) :** utilisation d'une **Régression Linéaire** (`LinearRegression`) entraînée après filtrage IQR. Le faible effectif disponible (63 lignes) rendait les modèles complexes instables ; la régression linéaire garantit une extrapolation cohérente et sans surapprentissage.

### 4.2. Consommation de référence (`fonction2`) : Régression Linéaire Multiple vs KNN
* **Approche testée et écartée :** l'algorithme des *k*-Plus Proches Voisins (`NearestNeighbors` sur variables standardisées) permet d'identifier des foyers voisins, mais devient très instable dès que le profil se situe dans une strate peu peuplée (le gouvernorat de *Sousse* ne compte que 11 relevés).
* **Choix retenu :** la **Régression Linéaire Multiple** (`LinearRegression`) modélise de manière continue et globale l'impact de chaque personne supplémentaire, de chaque mètre carré et du gouvernorat. Évaluée par **validation croisée à 5 plis (`cv=5`)**, elle surpasse la prédiction de référence par la médiane en erreur absolue moyenne (MAE) tout en conservant une généralisation fiable sur l'ensemble des régions.

### 4.3. Détection d'anomalies (`fonction2`) : Règles métier vs Isolation Forest
* **Approche testée et écartée :** un algorithme non supervisé `IsolationForest` (contamination fixée à 3 %) a été testé sur le vecteur `[profil, consommation, mois]`. Lors de simulations de fuites (consommation multipliée par 3), son **taux de détection (rappel) n'atteignait que 22,8 %**, pénalisé par la très forte dispersion naturelle des consommations entre foyers.
* **Choix retenu :** des **règles métier déterministes et explicables** :
  * Alerte de surconsommation majeure si la consommation dépasse **2,5 fois** la référence du profil.
  * Alerte de rupture temporelle si la consommation **double ($\ge 2\times$)** par rapport à la période précédente enregistrée, offrant une détection immédiate et compréhensible d'une fuite ou d'une panne d'appareil.

### 4.4. Tableau récapitulatif des choix techniques

| Composant | Méthode retenue | Alternative écartée | Critère décisif |
| :--- | :--- | :--- | :--- |
| **Nettoyage des factures** | Filtrage statistique IQR sur prix unitaire | Données brutes | Suppression des factures aberrantes sans perte des relevés valides |
| **Facturation Eau** | Barème SONEDE 2024 recalibré ($k=1{,}17$, fixe $=21$) | `HistGradientBoostingRegressor` | Respect exact des paliers tarifaires (évite la MAE élevée de 39 DT) |
| **Facturation Électricité** | `LinearRegression` sur relevés filtrés | Modèles ensemblistes | Stabilité et absence de surapprentissage sur un échantillon réduit (63 lignes) |
| **Profil de référence** | `LinearRegression` + encodage *One-Hot* | `NearestNeighbors` (KNN) | Robustesse statistique sur les gouvernorats à faible effectif (*Sousse*) |
| **Détection de fuites** | Seuils relatifs ($>2{,}5\times$ normal et $\ge 2\times$ précédent) | `IsolationForest` | Rappel insuffisant (22,8 %) de l'approche non supervisée sur les fuites |
| **Calcul d'objectif budget** | Recherche par dichotomie (40 itérations) | Inversion linéaire | Convergence exacte malgré les discontinuités de tranches tarifaires |

---

## 5. Architecture du Dépôt et Utilisation
```text
Pj_PY/
├── app.py                        # Interface web interactive (Streamlit)
├── collecte.py                   # Enregistrement local des analyses (CSV)
├── donnees.py                    # Chargement, validation et nettoyage des données
├── fonctions.py                  # Modèles ML, barème SONEDE, alertes et calcul de budget
├── etape2_analyse.py             # Analyse statistique exploratoire et graphiques
├── regenerer_dataset.py          # Script de préparation et nettoyage du dataset initial
├── dataset_regenere.xlsx         # Jeu de données final (1 028 lignes)
├── tableau_de_bord_etape2.png    # Visualisations de l'analyse exploratoire
└── logo.png                      # Logo de l'application
```
---
## 6. Installation et Exécution
### 6.1. Prérequis
```text
Le projet nécessite Python ainsi que les bibliothèques utilisées dans les différents fichiers.
Les principales bibliothèques sont :
NumPy
Pandas
Scikit-learn
Streamlit
Openpyxl
Matplotlib et Seaborn (pour les graphiques, si utilisés dans le script d'analyse)
```
---
### 6.2. Installation des bibliothèques
```text
Dans le terminal, exécuter : pip install numpy pandas scikit-learn streamlit openpyxl matplotlib seaborn
```
---
### 6.3. Lancement de l'application
```text
Se placer dans le dossier du projet puis exécuter :streamlit run app.py
L'application s'ouvre ensuite dans le navigateur et permet à l'utilisateur d'accéder aux différentes fonctionnalités de suivi et d'analyse.
