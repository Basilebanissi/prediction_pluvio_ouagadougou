# Prédiction du cumul pluviométrique annuel — Ouagadougou

## En bref

**Question :** peut-on prévoir la pluie d'une année à Ouagadougou, ou d'une saison
des pluies au Sahel central, à partir de données climatiques publiques ?

**Réponse :** pas de façon exploitable avec les méthodes testées. Aucun modèle ne
bat nettement une référence très simple, la moyenne des 10 dernières années.

1. **Les modèles n'apportent presque rien.** Régression linéaire et Random Forest,
   avec ou sans indices océaniques, ne font pas mieux que des références simples. Pour le
   cumul annuel à Ouagadougou, l'erreur moyenne est de 134 mm avec la meilleure
   régression, contre 113 mm avec la moyenne des 10 dernières années.
2. **El Niño a un effet réel, mais trop faible pour prévoir.** Sur 70 ans, les années
   El Niño tendent à être plus sèches au Sahel central (corrélation de -0,34 à
   -0,41 d'une année à l'autre). Même un El Niño parfaitement prévu ne réduirait
   pas l'erreur des modèles testés.
3. **Les pluies ont augmenté après 2010, surtout par retour à la normale.** Elles
   remontent après la sécheresse des années 1970-1980, sans retrouver le niveau
   des années 1950.
4. **Des modèles climatiques complets font à peine mieux.** Les prévisions
   saisonnières NMME réduisent l'erreur de 1 à 3 mm sur environ 40 mm, un gain non
   établi statistiquement.
5. **La méthode d'évaluation change tout.** Avec si peu d'années, le R² d'un même
   modèle va de -0,69 à 0,49 selon le découpage aléatoire (90 % des tirages). Chaque
   année est donc prédite à partir des seules années précédentes.

![Pluie de juin à septembre au Sahel central depuis 1951 : baisse jusqu'aux années 1980, puis remontée](images/pluie_sahel_depuis_1951.png)

*Pluie de juin à septembre au Sahel central depuis 1951, selon trois sources.*

**Données :** NASA POWER, CHIRPS, GPCC, CRU, une station au sol et les prévisions
NMME, de 1951 à 2025 selon les sources. **Outils :** Python, pandas, scikit-learn,
SciPy, Matplotlib.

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
- Vérification des pluies : CHIRPS v2 (UCSB) et station de
  Ouagadougou (GHCN-Daily, NOAA).
- Historique long depuis 1951 : GPCC v2022 (DWD) et CRU TS 4.10 (Université
  d'East Anglia, licence ODbL).
- Prévisions saisonnières : NMME (NOAA CPC), lancées début juin, 1982-2025.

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
9. Historique long du Sahel central depuis 1951 : effet de l'ENSO et prévision
10. Comparaison avec les prévisions saisonnières NMME

## Résultats

### Prévision du cumul annuel

| Modèle | MAE chronologique (mm) | R² chronologique | MAE leave-one-out (mm) | R² leave-one-out |
|---|---|---|---|---|
| Moyenne naïve | 150 | -0,33 | 123 | -0,05 |
| Moyenne des 10 dernières années | 113 | 0,19 | – | – |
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
| CHIRPS, cumul | +17 % | +9 à +25 % |
| NASA POWER, jours mesurés par la station | +33 % | +18 à +50 % |
| Station, jours mesurés | +24 % | +3 à +50 % |

La hausse apparaît dans les trois sources, mais son ampleur est incertaine et
NASA POWER la surestime peut-être. La station ne transmet qu'environ un jour sur
deux, d'où la comparaison sur les seuls jours mesurés.

![Cumul de juin à septembre à Ouagadougou selon NASA POWER et CHIRPS](images/nasa_power_et_chirps.png)

### Prévision du cumul de juin à septembre

Validation chronologique sur 2001-2024 :

| Modèle | MAE NASA POWER (mm) | R² NASA POWER | MAE CHIRPS (mm) | R² CHIRPS |
|---|---|---|---|---|
| Moyenne naïve | 132 | -0,31 | 79 | -0,73 |
| Moyenne des 10 dernières années | 116 | 0,13 | 64 | -0,01 |
| Tendance seule | 111 | 0,20 | 65 | 0,09 |
| Régression, indices océaniques | 121 | -0,20 | 80 | -0,78 |
| Régression, indices + tendance | 117 | 0,07 | 66 | 0,04 |
| Random Forest, indices océaniques | 126 | -0,22 | 85 | -1,10 |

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
| Random Forest, indices océaniques | 78 (13 %) | -0,16 | 43 (8 %) | -0,46 |

L'erreur relative est plus faible qu'à Ouagadougou (11 % contre 16 % avec
NASA POWER, 7 % contre 9 % avec CHIRPS), surtout parce que la pluie moyenne
d'une région varie moins d'une année à l'autre. Les indices océaniques de
printemps ne battent toujours pas les références simples.

Un lien avec l'ENSO apparaît pendant la saison : la corrélation entre la pluie et
l'ONI de juillet-septembre est de -0,27 (NASA POWER) et -0,28 (CHIRPS), juste
sous le seuil de significativité. L'ONI de mars-mai ne montre pas ce lien.

### Historique long depuis 1951 (Sahel central)

**L'effet de l'ENSO se confirme, mais il est faible.** Corrélation entre la pluie de
juin à septembre et l'ONI de juillet-septembre (p-values approximatives) :

| Mesure | GPCC (1951-2020) | CRU (1951-2024) |
|---|---|---|
| Variations d'une année à l'autre | -0,34 (p = 0,004) | -0,41 (p = 0,0003) |
| Sans tendance linéaire | -0,22 (p = 0,07) | -0,23 (p = 0,05) |

Les années El Niño tendent à être plus sèches. Le lien est du même ordre sur
1951-1980 et depuis 1981.

**Il n'améliore pas la prévision.** Validation chronologique à partir de 1981, avec
un entraînement depuis 1951 :

| Modèle | MAE GPCC (mm) | R² GPCC | MAE CRU (mm) | R² CRU |
|---|---|---|---|---|
| Moyenne naïve | 60 | -0,22 | 63 | -0,21 |
| Tendance seule | 68 | -0,60 | 74 | -0,63 |
| Moyenne des 10 dernières années | 51 | 0,04 | 53 | 0,12 |
| Régression, indices de printemps | 60 | -0,36 | 63 | -0,33 |
| 10 ans + indices de printemps | 54 | -0,15 | 57 | -0,06 |
| 10 ans + ENSO parfaitement prévu (théorique) | 51 | -0,03 | 53 | 0,08 |

**La hausse après 2010 est surtout un retour vers le niveau d'avant la sécheresse.**
Les pluies ont baissé des années 1950 aux années 1980, puis sont remontées, sans
retrouver le niveau de 1951-1960 dans GPCC et CRU (526 contre 592 mm et 565
contre 634 mm en 2011-2020).

**Limites :** GPCC, CRU et CHIRPS partagent une partie de leurs stations. Le nombre
de stations GPCC dans la zone passe de plus de 200 dans les années 1980 à une
quinzaine après 2010 : les années récentes sont moins fiables.

### Comparaison avec les prévisions saisonnières NMME

Le NMME réunit plusieurs modèles climatiques américains et canadiens. L'indice
utilisé est la probabilité d'une saison plus humide que la normale moins celle
d'une saison plus sèche, sur le Sahel central, dans les prévisions de début juin.
Validation chronologique à partir de 2001 :

| Prévision | MAE GPCC (mm) | R² GPCC | MAE CRU (mm) | R² CRU |
|---|---|---|---|---|
| Moyenne naïve | 38 | -0,04 | 45 | -0,07 |
| Moyenne des 10 dernières années | 40 | -0,05 | 45 | -0,04 |
| NMME mensuel | 41 | -0,25 | 49 | -0,20 |
| NMME saisonnier | 38 | -0,11 | 46 | -0,10 |
| 10 ans + NMME mensuel | 39 | 0,07 | 43 | 0,05 |
| 10 ans + NMME saisonnier | 38 | 0,13 | 43 | 0,07 |

![Indice NMME de début juin et pluie observée au Sahel central](images/previsions_nmme.png)

**NMME capte la remontée des pluies, mais mal les variations d'une année à
l'autre** : avec CRU, la corrélation passe de 0,42 à 0,15 une fois la tendance
retirée (indice mensuel). Le gain sur la moyenne des 10 dernières années est de
1 à 3 mm et n'est pas statistiquement établi.

## Conclusion
Aucun modèle n'atteint une performance exploitable, ni à Ouagadougou ni sur le
Sahel central. La moyenne des 10 dernières années est la référence la plus solide :
elle suit les longues périodes sèches et humides. La droite de tendance, bonne
depuis 1981, échoue dès qu'on remonte à 1951.

L'ENSO a bien un effet sur la pluie du Sahel central, visible sur 70 ans, mais il
n'explique qu'une petite partie des variations. Même parfaitement prévu, il ne
suffirait pas à améliorer la prévision avec les modèles testés ici.

Les prévisions saisonnières NMME, issues de modèles climatiques complets, font à
peine mieux. La difficulté vient donc surtout de la faible prévisibilité de la pluie
dans cette zone, pas seulement de la simplicité des modèles de ce projet.

## Pistes d'amélioration
- Comparer aux prévisions saisonnières européennes (Copernicus C3S)
- Prédire une probabilité de saison sèche ou humide plutôt qu'un cumul en mm
- Tester d'autres facteurs connus de la mousson, comme la température de la Méditerranée
- Obtenir les relevés complets de l'agence météorologique nationale (ANAM)

## Structure du dépôt
- `notebook.ipynb` : analyse complète
- `data/nasa_power_ouagadougou_1981_2024.csv` : copie locale des données NASA POWER
- `data/oni_noaa.csv` : copie locale de l'indice ENSO (ONI)
- `data/atlantique_tna_tsa.csv` : indices mensuels de l'Atlantique tropical
- `data/chirps_juin_septembre_1981_2024.csv` : pluies CHIRPS de juin à septembre, à Ouagadougou et sur le Sahel central
- `data/station_ouagadougou_1981_2024.csv` : pluies journalières de la station
- `data/nasa_power_sahel_central_1981_2024.csv` : pluies mensuelles NASA POWER du Sahel central
- `data/sahel_central_gpcc_cru_1951_2024.csv` : pluies mensuelles GPCC et CRU du Sahel central
- `data/nmme_juin_sahel_central_1982_2025.csv` : prévisions NMME de début juin sur le Sahel central
- `images/` : graphiques du README, extraits du notebook
- `requirements.txt` : dépendances
- `README.md` : ce fichier

## Installation
```bash
pip install -r requirements.txt
```
