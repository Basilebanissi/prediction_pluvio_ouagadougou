# Prédiction du cumul pluviométrique annuel — Ouagadougou

## Contexte
Projet exploratoire visant à prédire le cumul pluviométrique annuel 
à Ouagadougou (Burkina Faso) à partir de données climatiques historiques,
dans le cadre d'un apprentissage autodidacte en data science.

## Source des données
Données journalières (précipitations, température) de 2000 à 2024,
récupérées via l'API NASA POWER (power.larc.nasa.gov) pour les 
coordonnées de Ouagadougou (12.37°N, 1.52°W).

## Méthodologie
1. Récupération des données via l'API NASA POWER
2. Nettoyage et typage (dates, valeurs numériques)
3. Analyse exploratoire (EDA) : tendance interannuelle, saisonnalité mensuelle, relation précipitation/température
4. Modélisation : régression linéaire et Random Forest pour prédire
   le cumul de l'année N+1 à partir du cumul et de la température de l'année N
5. Évaluation : validation chronologique (chaque année est prédite à partir
   des seules années précédentes) et leave-one-out, avec comparaison à une
   référence naïve (moyenne des années d'entraînement)

## Résultats

| Modèle | MAE chronologique (mm) | R² chronologique | MAE leave-one-out (mm) | R² leave-one-out |
|---|---|---|---|---|
| Moyenne naïve | 147 | -1,52 | 134 | -0,09 |
| Régression linéaire | 131 | -1,11 | 131 | -0,11 |
| Random Forest | 127 | -1,52 | 137 | -0,25 |

Un seul découpage aléatoire serait trompeur avec si peu de données : sur
100 tirages, le R² de la régression linéaire a une médiane de -0,35, et 90 %
des valeurs sont comprises entre -2,55 et 0,20.

Le cumul annuel augmente d'environ 16 mm par an sur 2000-2024. Cette tendance
reste à confirmer avec des relevés de stations, car NASA POWER fournit des
estimations et non des mesures au sol.

## Conclusion
Aucun des deux modèles n'atteint une performance exploitable : les R² sont
négatifs et le gain sur la moyenne naïve est faible ou nul. Avec seulement
24 observations annuelles et deux features simples, le problème est mal posé :
la pluviométrie sahélienne dépend de facteurs climatiques globaux 
(ex : oscillations ENSO) absents de ce jeu de données local. 

Ce résultat illustre une limite réelle et documentée de la prévision 
climatique saisonnière à partir de données locales seules.

## Pistes d'amélioration
- Intégrer des indices climatiques globaux (ENSO, SST Atlantique)
- Utiliser des données mensuelles plutôt qu'annuelles (plus d'observations)
- Explorer des modèles de séries temporelles dédiés (ARIMA, Prophet)

## Structure du dépôt
- `notebook.ipynb` : analyse complète
- `data/nasa_power_ouagadougou.csv` : copie locale des données NASA POWER
- `requirements.txt` : dépendances
- `README.md` : ce fichier

## Installation
```bash
pip install -r requirements.txt
```
