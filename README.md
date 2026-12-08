<div align="center">
  <img src="logo.png" alt="Logo Suivi de Consommation" width="100"/>
  <h1>Rapport de Projet — Suivi et Analyse de Consommation<br>(Eau & Électricité)</h1>
  <p><b>Modélisation hybride, analyse exploratoire et application web interactive pour les ménages tunisiens (SONEDE & STEG)</b></p>
</div>

---

## 1. Introduction et Contexte du Projet

La maîtrise des dépenses en eau et en électricité représente un enjeu concret pour les ménages tunisiens face à la tarification progressive, aux variations saisonnières et aux écarts de consommation selon le profil du logement. Ce projet vise à concevoir une application web interactive (**Streamlit**) accompagnée d'un pipeline de traitement des données et de modélisation pour suivre les relevés de compteurs (**SONEDE** pour l'eau et **STEG** pour l'électricité) à travers **3 fonctions** principales, complétées par un module de collecte et de suivi historique :

1. **Projection et estimation financière (`fonction1`) :** projette la consommation sur la période de facturation (`nb_mois`), estime le montant de la facture en dinars (**DT**) avec une fourchette d'incertitude et simule l'économie réalisée en cas de baisse de consommation (`-10 %` dans le calcul de base et `0–50 %` via le curseur interactif de `app.py`)[cite: 3, 5].
2. **Analyse comparative par profil et alertes (`fonction2`) :** compare la consommation mensuelle du foyer à celle de ménages de profil comparable (gouvernorat, nombre de personnes, superficie), attribue un niveau (*économe*, *normal*, *élevé*, *gros consommateur*) et génère des alertes explicites en cas de surconsommation marquée (`> 2,5x` la référence), de doublement par rapport à la période précédente ou d'économie potentielle (`ratio > 1,3`)[cite: 3].
3. **Pilotage budgétaire par dichotomie (`fonction3`) :** compare la facture projetée à un budget cible fixé en dinars (DT) et détermine la réduction mensuelle nécessaire (en volume et en pourcentage) pour rester dans l'enveloppe prévue[cite: 3].

En complément de ces 3 fonctions, les modules **`collecte.py` et `app.py`** assurent la collecte, l'importation en masse (`.xlsx` ou `.csv`) et l'enregistrement local des analyses dans `foyers_saisis.csv` afin d'afficher l'historique mensuel du foyer[cite: 5, 6].

---

## 2. Sources et Préparation des Données

L'architecture du projet repose sur un jeu de données réel collecté et nettoyé, complété par un module d'historique utilisateur et un script de régénération pour les tests :

### 2.1. Jeu de données réel nettoyé (`dataset_nettoye.xlsx`)
Le jeu de données réel est structuré en deux onglets dans `dataset_nettoye.xlsx` :
- **Onglet `Donnees` (128 relevés exploitables sur 42 foyers) :**
  - **Eau (SONEDE) :** **65 relevés**, avec une consommation mensuelle moyenne de **13,97 m³/mois** (médiane **10,67 m³/mois**, écart-type **12,25**, coefficient de variation **87,7 %**) et des factures moyennes de **97,13 DT** (médiane **54,60 DT**).
  - **Électricité (STEG) :** **63 relevés**, avec une consommation mensuelle moyenne de **99,94 kWh/mois** (médiane **86,75 kWh/mois**, écart-type **69,37**, coefficient de variation **69,4 %**) et des factures moyennes de **191,02 DT** (médiane **109,00 DT**).
  - **Couverture géographique :** les relevés exploitables portent principalement sur **Nabeul** (82 lignes) et **Ariana** (45 lignes), avec 1 ligne sur **Sousse**.
- **Onglet `A_verifier` (45 lignes) :** regroupe les relevés écartés ou signalés lors du contrôle qualité (index incohérents, montants atypiques, dates ou valeurs à vérifier).

### 2.2. Barème tarifaire officiel de la SONEDE (arrêté de mars 2024)
Pour l'eau, la tarification repose sur un **barème progressif par tranches de volume trimestriel** (`20`, `40`, `70`, `100`, `150` m³ et au-delà, de `0,200` à `2,310 DT/m³`), où le tarif de la tranche atteinte s'applique au volume trimestriel. Ce barème est intégré dans `fonctions.py` et calibré sur les factures récentes ($\ge$ avril 2024) via un facteur multiplicatif (`k = 1,17`) et une composante fixe (`21 DT`).

### 2.3. Historique dynamique (`foyers_saisis.csv`) et régénération (`regenerer_dataset.py`)
- **Suivi des saisies (`collecte.py`) :** chaque analyse enregistrée depuis `app.py` est ajoutée à `foyers_saisis.csv`, permettant de tracer l'évolution mensuelle du foyer (`graphique_historique`) et de récupérer la consommation de la période précédente lorsqu'elle n'est pas saisie manuellement.
- **Régénération de données (`regenerer_dataset.py`) :** permet de produire un jeu de test (`dataset_regenere.xlsx`, également structuré en `Donnees` et `A_verifier`) avec des anomalies injectées (`--taux-anomalies`) pour valider le pipeline et le tableau de bord.

### 2.4. Nettoyage et contrôle qualité (`donnees.py` & `etape2_analyse.py`)
Le module `donnees.py` vérifie les colonnes obligatoires, parse les dates et les nombres (avec prise en charge de la virgule décimale), supprime les lignes comportant des dates futures ou des consommations/durées nulles, et construit les matrices de profils (`nb_personnes_est`, `superficie_m2_est` et encodage indicatif du gouvernorat). En complément, `etape2_analyse.py` génère la vue synthétique `tableau_de_bord_etape2.png` et exporte les relevés atypiques dans `anomalies.csv` (détection par IQR et z-score robuste).

<div align="center">
  <img src="tableau_de_bord_etape2.png" alt="Tableau de bord Analyse Exploratoire" width="850"/>
  <p><i>Figure 1 : Synthèse de l'analyse exploratoire (distributions asymétriques, comparaison selon les profils, corrélations et consommations inhabituelles).</i></p>
</div>

---

## 3. Techniques Utilisées

Le projet combine des méthodes statistiques, des modèles d'apprentissage automatique et un calcul numérique répartis entre `donnees.py`, `etape2_analyse.py`, `fonctions.py`, `collecte.py` et `app.py` :

1. **Analyse statistique non paramétrique (`etape2_analyse.py`) :** calcul de la moyenne, de la médiane, de l'écart-type, du coefficient de variation, de l'écart interquartile (IQR) et de la **corrélation de rang de Spearman**, adaptée aux distributions asymétriques des consommations domestiques.
2. **Projection et estimation de facture avec fourchette (`fonction1`) :** projection linéaire de la consommation sur `nb_mois * 30` jours, estimation du coût (`_facture`) et calcul d'une fourchette symétrique (`facture_min_DT` / `facture_max_DT`) fondée sur le **60ᵉ percentile des écarts absolus** observés sur les lignes fiables (filtrées par IQR sur le prix unitaire).
3. **Modélisation du profil de référence (`fonction2`) :** régression linéaire (`LinearRegression`) entraînée sur le vecteur de profil (`nb_personnes_est`, `superficie_m2_est` et variables indicatrices des gouvernorats) pour estimer la consommation mensuelle attendue (`attendue`), comparer au ratio réel et formuler des alertes orientées action.
4. **Détection d'anomalies et recherche budgétaire par dichotomie (`fonction2` & `fonction3`) :** combinaison de règles de seuil (`> 2,5x` la consommation attendue et `>= 2x` la période précédente) et d'une **recherche par dichotomie (40 itérations)** dans `fonction3` pour trouver la consommation mensuelle maximale compatible avec un budget donné en DT.

---

## 4. Argumentation du Choix des Modèles et Évaluation

Les choix de modélisation ont été guidés par la taille réelle du jeu nettoyé (`128` lignes, dont `65` pour l'eau et `63` pour l'électricité), par les règles tarifaires et par l'exigence de validation sans fuite entre périodes d'un même foyer (`GroupKFold` / `GroupShuffleSplit` par `foyer_ref`).

### 4.1. Estimation de la facture (`fonction1`) : Approche hybride SONEDE + Régression linéaire STEG
- **Limite d'un modèle purement statistique/ensembliste sur la facture :** sur un jeu de taille modérée avec des paliers tarifaires et des composantes fixes/taxes, un modèle générique non contraint par la structure tarifaire peut manquer de régularité ou d'interprétabilité.
- **Choix retenu :**
  - **Eau (`SONEDE`) :** utilisation du barème officiel trimestriel recalibré (`k = 1,17`, `fixe = 21 DT`), qui respecte directement la logique des tranches de consommation et produit une fourchette d'incertitude lisible pour l'utilisateur.
  - **Électricité (`STEG`) :** régression linéaire (`LinearRegression`) entraînée sur les relevés fiables (`conso_mensuelle` vers le montant mensuel), offrant un comportement stable et monotone sur les `63` relevés disponibles.

### 4.2. Consommation de référence (`fonction2`) : Régression linéaire vs modèles non linéaires (`GroupKFold`)
- **Évaluation par `GroupKFold` (`n_splits=5`) sur `dataset_nettoye.xlsx` :** lors de l'évaluation groupée par `foyer_ref` sur la prédiction de `conso_mensuelle` :
  - **Eau (`n=65`) :** `LinearRegression` obtient **MAE = 7,45 m³** (`R² = 0,032`), devant la médiane (`MAE = 8,04 m³`), `HistGradientBoostingRegressor` (`MAE = 7,90 m³`, `R² = 0,053`) et `RandomForestRegressor` (`MAE = 7,94 m³`, `R² = -0,013`).
  - **Électricité (`n=63`) :** `LinearRegression` obtient **MAE = 41,46 kWh** (`R² = 0,186`), nettement devant la médiane (`MAE = 51,20 kWh`), `HistGradientBoostingRegressor` (`MAE = 46,26 kWh`, `R² = 0,086`) et `RandomForestRegressor` (`MAE = 46,39 kWh`, `R² = 0,161`).
- **Choix retenu :** la **Régression Linéaire** (`LinearRegression`) est retenue pour `M_CONSO` car elle évite le surapprentissage des arbres sur un échantillon réduit (`63–65` lignes) tout en conservant une erreur moyenne plus faible que la référence médiane.

### 4.3. Détection d'anomalies (`fonction2`) : Règles explicables vs `IsolationForest`
- **Test sur anomalies simulées (`x3` avec `GroupShuffleSplit`) :** dans l'évaluation comparative sur `dataset_nettoye.xlsx`, `IsolationForest` (`contamination=0.03`) présente un rappel limité (**0,136** sur l'eau et **0,227** sur l'électricité), tandis que le seuil relatif (`> 2,5x` la référence) atteint un rappel de **0,364** (`F1 = 0,516`) sur l'eau et **0,727** (`F1 = 0,762`) sur l'électricité.
- **Choix retenu :** conserver des **règles explicables et transparentes** (`> 2,5x` le profil attendu et `>= 2x` la période précédente), complétées par une recommandation d'économie chiffrée dès que `ratio > 1,3`.

### 4.4. Tableau récapitulatif des choix techniques

| Composant | Méthode retenue | Alternative comparée | Justification sur le projet |
| :--- | :--- | :--- | :--- |
| **Nettoyage & contrôle** | Filtrage des lignes invalides + IQR sur prix unitaire (`donnees.py` / `fonctions.py`) | Données brutes sans filtrage | Écarte les relevés aberrants et isole les cas suspects dans `A_verifier` |
| **Facture Eau (`fonction1`)** | Barème SONEDE recalibré (`k=1,17`, fixe `21 DT`) + marge P60 | Modèle ML non contraint | Respecte le barème par tranches et donne une fourchette compréhensible |
| **Facture Électricité (`fonction1`)** | `LinearRegression` sur lignes fiables | Modèles complexes sur petit échantillon | Stabilité et simplicité sur `63` relevés disponibles |
| **Profil attendu (`fonction2`)** | `LinearRegression` + indicatrices gouvernorat | `RandomForest`, `HistGB`, médiane | Meilleure MAE en validation groupée par foyer (`7,45 m³` et `41,46 kWh`) |
| **Alertes (`fonction2`)** | Seuils explicables (`> 2,5x` profil, `>= 2x` précédent) | `IsolationForest` (`contamination=0.03`) | Meilleur rappel sur les hausses marquées et message clair pour l'utilisateur |
| **Budget (`fonction3`)** | Dichotomie (40 itérations) | Calcul direct | Gère proprement les variations non linéaires de la facture |

---

## 5. Architecture du Dépôt et Utilisation

```text
Pj_PY/
├── app.py                        # Interface web interactive Streamlit ("Mon analyse" & "Historique")
├── collecte.py                   # Enregistrement des saisies dans foyers_saisis.csv
├── donnees.py                    # Chargement, nettoyage et préparation des données (D et P)
├── fonctions.py                  # Calculs facture (fonction1), profil/alertes (fonction2) et budget (fonction3)
├── etape2_analyse.py             # Analyse exploratoire, tableau de bord et export anomalies.csv
├── regenerer_dataset.py          # Génération d'un jeu de données de test (dataset_regenere.xlsx)
├── dataset_nettoye.xlsx          # Jeu de données réel nettoyé (onglets Donnees et A_verifier)
├── dataset_regenere.xlsx         # Jeu de données généré pour tests et simulations
├── tableau_de_bord_etape2.png    # Tableau de bord issu de l'analyse exploratoire
├── logo.png                      # Logo de l'application
└── TEST.xlsb                     # Fichier de test pour l'import par lot
---
## <b>6. Installation et Exécution</b>

---

### <b>6.1. Prérequis</b>

Le projet nécessite **Python** ainsi que les bibliothèques utilisées dans les différents scripts (`donnees.py`, `etape2_analyse.py`, `fonctions.py`, `collecte.py`, `regenerer_dataset.py` et `app.py`) :

* **NumPy** et **Pandas** (manipulation des données et calculs numériques)
* **Scikit-learn** (modèles de régression, validation croisée et benchmarks)
* **Streamlit** (interface web interactive)
* **Openpyxl** (lecture et écriture des fichiers Excel `.xlsx`)
* **Matplotlib** et **Seaborn** (graphiques et tableau de bord d'analyse exploratoire)

---

### <b>6.2. Installation des bibliothèques</b>

Dans le terminal, exécuter :

```bash
pip install numpy pandas scikit-learn streamlit openpyxl matplotlib seaborn
### 6.3. Lancement de l'application
```text
Se placer dans le dossier du projet puis exécuter :streamlit run app.py
L'application s'ouvre ensuite dans le navigateur et permet à l'utilisateur d'accéder aux différentes fonctionnalités de suivi et d'analyse.
