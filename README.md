# Prédiction du cumul pluviométrique annuel — Ouagadougou

## Contexte
Projet exploratoire visant à prédire le cumul pluviométrique annuel 
à Ouagadougou (Burkina Faso) à partir de données climatiques historiques,
dans le cadre d'un apprentissage autodidacte en data science.

## Source des données
- Données journalières (précipitations, température) de 1981 à 2024,
  récupérées via l'API NASA POWER (power.larc.nasa.gov) pour les
  coordonnées de Ouagadougou (12.37°N, 1.52°W).
- Indice ENSO : ONI (Oceanic Niño Index) de la NOAA (cpc.ncep.noaa.gov).

## Méthodologie
1. Récupération des données via l'API NASA POWER et de l'indice ENSO (NOAA)
2. Nettoyage et typage (dates, valeurs numériques)
3. Analyse exploratoire (EDA) : tendance interannuelle, saisonnalité mensuelle, relations précipitation/température et précipitation/ENSO
4. Modélisation : régression linéaire et Random Forest pour prédire
   le cumul de l'année N+1 à partir du cumul et de la température de l'année N,
   avec et sans l'indice ENSO d'octobre-décembre de l'année N
5. Évaluation : validation chronologique (chaque année de 2001 à 2024 est
   prédite à partir des seules années précédentes) et leave-one-out, avec
   comparaison à une référence naïve (moyenne des années d'entraînement)

## Résultats

| Modèle | MAE chronologique (mm) | R² chronologique | MAE leave-one-out (mm) | R² leave-one-out |
|---|---|---|---|---|
| Moyenne naïve | 150 | -0,33 | 123 | -0,05 |
| Régression linéaire | 134 | -0,11 | 108 | 0,15 |
| Régression linéaire + ENSO | 134 | -0,13 | 108 | 0,12 |
| Random Forest | 144 | -0,27 | 131 | -0,21 |
| Random Forest + ENSO | 147 | -0,32 | 129 | -0,20 |

**ENSO n'améliore pas les prévisions.** Sa corrélation avec le cumul de l'année
suivante est quasi nulle (0,04).

**L'historique 1981-1999 n'aide pas non plus.** Pour prédire 2013-2024, la MAE de
la régression linéaire est de 136 mm avec un entraînement depuis 1981, contre
131 mm depuis 2000.

**Le niveau des pluies change après 2010** : 690 à 770 mm par an en moyenne
selon la décennie jusqu'en 2010, environ 930 mm sur 2011-2024. À confirmer avec
des relevés de stations, car NASA POWER fournit des estimations et non des
mesures au sol.

## Conclusion
Aucun modèle n'atteint une performance exploitable : en validation
chronologique, tous les R² sont négatifs. La régression linéaire fait un peu
mieux que la moyenne naïve, surtout parce qu'elle suit le changement de niveau
des pluies. Une fois la tendance retirée, le cumul d'une année ne dit presque
rien du suivant.

Avec 43 observations annuelles, ces résultats ne prouvent pas que l'ENSO est
sans effet sur la pluie à Ouagadougou. Ils montrent que cet indice, pris seul en
fin d'année précédente, ne suffit pas à prévoir le cumul annuel.

## Pistes d'amélioration
- Comparer NASA POWER à des relevés de stations ou à d'autres produits (CHIRPS)
- Ajouter les températures de surface de l'Atlantique tropical
- Prédire le cumul de juin à septembre à partir d'indices du printemps
- Passer à une échelle mensuelle, en prédisant les écarts à la moyenne de chaque mois

## Structure du dépôt
- `notebook.ipynb` : analyse complète
- `data/nasa_power_ouagadougou_1981_2024.csv` : copie locale des données NASA POWER
- `data/oni_noaa.csv` : copie locale de l'indice ENSO (ONI)
- `requirements.txt` : dépendances
- `README.md` : ce fichier

## Installation
```bash
pip install -r requirements.txt
```
