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
- Températures de l'Atlantique tropical : indices TNA et TSA (NOAA PSL).
- Vérification des pluies : CHIRPS v2 (UCSB, via l'IRI) et station de
  Ouagadougou (GHCN-Daily, NOAA).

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
6. Vérification de la hausse des pluies après 2010 avec CHIRPS et la station
7. Prévision du cumul de juin à septembre à partir des indices océaniques de
   mars à mai (Atlantique et ENSO)
8. Même prévision sur la pluie moyenne du Sahel central (11-16°N, 5°W-5°E)

## Résultats

### Prévision du cumul annuel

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

### La hausse des pluies après 2010 est-elle réelle ?

Hausse moyenne entre 1981-2010 et 2011-2024, de juin à septembre :

| Source | Hausse | Intervalle à 95 % |
|---|---|---|
| NASA POWER, cumul | +30 % | +17 à +43 % |
| CHIRPS, cumul | +16 % | +8 à +25 % |
| NASA POWER, jours mesurés par la station | +33 % | +18 à +50 % |
| Station, jours mesurés | +24 % | +3 à +50 % |

La hausse apparaît dans les trois sources, mais son ampleur est incertaine et
NASA POWER la surestime peut-être. La station ne transmet qu'environ un jour sur
deux, d'où la comparaison sur les seuls jours mesurés.

### Prévision du cumul de juin à septembre

Validation chronologique sur 2001-2024 :

| Modèle | MAE NASA POWER (mm) | R² NASA POWER | MAE CHIRPS (mm) | R² CHIRPS |
|---|---|---|---|---|
| Moyenne naïve | 132 | -0,31 | 78 | -0,67 |
| Moyenne des 10 dernières années | 116 | 0,13 | 66 | -0,04 |
| Tendance seule | 111 | 0,20 | 66 | 0,05 |
| Régression, indices océaniques | 121 | -0,20 | 76 | -0,67 |
| Régression, indices + tendance | 117 | 0,07 | 67 | 0,02 |
| Random Forest, indices océaniques | 126 | -0,22 | 78 | -0,79 |

### Prévision sur le Sahel central

Pluie moyenne de juin à septembre sur la zone 11-16°N, 5°W-5°E, validation
chronologique sur 2001-2024 :

| Modèle | MAE NASA POWER (mm) | R² NASA POWER | MAE CHIRPS (mm) | R² CHIRPS |
|---|---|---|---|---|
| Moyenne naïve | 85 (15 %) | -0,46 | 47 (9 %) | -0,73 |
| Moyenne des 10 dernières années | 65 (11 %) | 0,20 | 37 (7 %) | 0,02 |
| Tendance seule | 63 (11 %) | 0,24 | 42 (8 %) | -0,04 |
| Régression, indices océaniques | 78 (13 %) | -0,17 | 39 (7 %) | -0,37 |
| Régression, indices + tendance | 66 (11 %) | 0,17 | 44 (8 %) | -0,09 |
| Random Forest, indices océaniques | 78 (13 %) | -0,16 | 43 (8 %) | -0,45 |

L'erreur relative est plus faible qu'à Ouagadougou (11 % contre 16 % avec
NASA POWER, 7 % contre 10 % avec CHIRPS), surtout parce que la pluie moyenne
d'une région varie moins d'une année à l'autre. Les indices océaniques de
printemps ne battent toujours pas les références simples.

Un lien avec l'ENSO apparaît pendant la saison : la corrélation entre la pluie et
l'ONI de juillet-septembre est de -0,27 (NASA POWER) et -0,28 (CHIRPS), juste
sous le seuil de significativité. L'ONI de mars-mai ne montre pas ce lien.

## Conclusion
Aucun modèle n'atteint une performance exploitable, ni à Ouagadougou ni sur le
Sahel central. Les pluies ont augmenté après 2010, et des références simples
(droite de tendance, moyenne des 10 dernières années) font au moins aussi bien
que les modèles basés sur les indices océaniques. La variabilité d'une année à
l'autre reste en grande partie non expliquée par les variables testées.

Avec 43 ou 44 observations annuelles, ces résultats ne prouvent pas que l'ENSO ou
l'Atlantique sont sans effet sur la pluie. Ils montrent que ces indices, connus
avant la saison et utilisés simplement, ne suffisent pas à la prévoir.

## Pistes d'amélioration
- Utiliser des prévisions d'ENSO pour juillet-septembre plutôt que sa valeur au printemps
- Allonger l'historique avec des données de pluie remontant avant 1981 (GPCC, CRU)
- Obtenir les relevés complets de l'agence météorologique nationale (ANAM)

## Structure du dépôt
- `notebook.ipynb` : analyse complète
- `data/nasa_power_ouagadougou_1981_2024.csv` : copie locale des données NASA POWER
- `data/oni_noaa.csv` : copie locale de l'indice ENSO (ONI)
- `data/atlantique_tna_tsa.csv` : indices mensuels de l'Atlantique tropical
- `data/chirps_ouagadougou_1981_2024.csv` : pluies mensuelles CHIRPS
- `data/station_ouagadougou_1981_2024.csv` : pluies journalières de la station
- `data/sahel_central_1981_2024.csv` : pluies mensuelles moyennes du Sahel central
- `requirements.txt` : dépendances
- `README.md` : ce fichier

## Installation
```bash
pip install -r requirements.txt
```
