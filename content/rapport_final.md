# Rapport final

## 1. Contexte et objectifs

Lorsque la ville se calme et que l'on cherche à s'endormir, le bruit des voitures peut vite devenir dérangeant. Pourtant, tous les quartiers d'une même ville ne sont pas exposés de la même manière à ces nuisances.

Ayant grandi à Vevey, je connais les différents quartiers de la commune et notamment les grands axes routiers où se trouvent de nombreux logements. J'ai donc choisi de m'intéresser à la répartition spatiale du bruit routier nocturne.

L'objectif principal de mon projet est de déterminer dans quelle mesure la distance aux différentes catégories de routes permet, à elle seule, de prédire les niveaux de bruit routier nocturne. J'ai volontairement choisi de ne pas prendre en compte l'intensité du trafic, la vitesse des véhicules, les bâtiments ou la topographie.

**Question de recherche :** Dans quelle mesure la distance aux différentes catégories de routes permet-elle d'expliquer et de prédire la répartition spatiale du bruit routier nocturne dans la commune de Vevey ?

Je formule trois hypothèses :

- **H1 :** Le bruit routier nocturne diminue lorsque la distance aux routes augmente.
- **H2 :** La transformation logarithmique des distances permet de mieux représenter cette relation.
- **H3 :** Les routes de grande largeur et les routes de transit présentent une relation plus forte entre le bruit et la distance.

Pour répondre à cette question, je compare deux modèles de classification, puis je réalise deux cartes : une carte avec les classes de bruit nocturne prédites par mon modèle et une carte avec les classes de bruit nocturne de référence.

À travers ce rapport, je souhaite également identifier les secteurs les plus exposés au bruit et ouvrir la discussion sur les possibilités d'amélioration du cadre de vie des habitants dans une perspective d'aménagement urbain.

## 2. Méthodologie

### 2.1 Géodonnées

Pour réaliser ce projet, j'utilise trois géodonnées disponibles publiquement, toutes dans le système de coordonnées suisse CH1903+ / LV95 (EPSG:2056).

| Données | Source | Précision géométrique ou résolution |
|---|---|---|
| Limites communales (polygones) | [swisstopo – swissTLMRegio, 2026](https://www.swisstopo.admin.ch/fr/modele-du-territoire-swisstlmregio) | 20 à 60 m |
| Réseau routier (lignes) | [swisstopo – swissTLM3D, 2026](https://www.swisstopo.admin.ch/de/landschaftsmodell-swisstlm3d) | 0,2 à 1,5 m |
| Bruit routier nocturne (raster) | [OFEV – sonBASE, état 2021](https://www.bafu.admin.ch/fr/bruit-donnees-sig) | Résolution de 10 × 10 m |

Les limites communales permettent de délimiter ma zone d'étude, tandis que le réseau routier me permet de calculer les variables explicatives. Le raster du bruit routier nocturne constitue ma donnée de référence. 

### 2.2 Chaîne de prétraitements

Afin de limiter la taille des fichiers, j'ai préalablement sélectionné la commune de Vevey et découpé le réseau routier dans QGIS. Toutes les étapes suivantes sont réalisées en Python.

Je divise la commune en cellules de 50 × 50 m, auxquelles j'attribue une valeur moyenne de bruit pondérée par la surface de recouvrement des pixels du raster. Chaque cellule est ensuite représentée par son centroïde.

Pour chaque centroïde, je calcule la distance à la route la plus proche pour quatre catégories : les routes de 3 m, de 4 m, de 6 m et les routes de transit. Je calcule également le logarithme de ces distances afin de mieux représenter la diminution du bruit avec l'éloignement.

J'obtiens ainsi un tableau d'analyse contenant 1 116 observations. L'ensemble de la chaîne de prétraitements est présenté en annexe.

### 2.3 Modélisation

Afin de tenir compte de la proximité spatiale des observations, je sépare mes données par blocs de 500 × 500 m. Le jeu d'entraînement contient 893 observations et le jeu de test 223 observations.

J'analyse les corrélations entre le bruit et les distances sur le jeu d'entraînement afin de sélectionner les variables explicatives les plus pertinentes.

Je répartis ensuite les valeurs de bruit en trois classes: faible, moyen et élevé, à partir des quantiles du jeu d'entraînement. Ces classes sont propres à mon étude.

Je compare finalement deux modèles de classification, la régression logistique et la forêt aléatoire, à l'aide de plusieurs indicateurs de performance. J'utilise également la méthode du bootstrap par blocs spatiaux pour estimer les intervalles de confiance de leur exactitude.

## 3. Résultats

### 3.1 Répartition initiale du bruit routier nocturne

La carte du bruit routier nocturne montre une répartition inégale des nuisances sur le territoire de Vevey. Les niveaux les plus élevés, dépassant localement 60 dB(A), se concentrent principalement le long des grands axes routiers. À l'inverse, le sud-ouest de la commune présente des niveaux de bruit plus faibles.

![Répartition du bruit routier nocturne](img/carte_bruit_10m.png)

*Figure 1: Répartition spatiale du bruit routier nocturne à Vevey.*

### 3.2 Relation entre le bruit et la distance aux routes

Les corrélations obtenues pour les routes de 3 m et de 4 m sont très faibles. En revanche, la transformation logarithmique améliore la corrélation pour les routes de 6 m, qui passe de −0,127 à −0,357, ainsi que pour les routes de transit, où elle passe de −0,099 à −0,262.

![Corrélations de Pearson](img/graphique_correlations.png)

*Figure 2: Comparaison des corrélations entre le bruit et les distances brutes et logarithmiques.*

Ces résultats soutiennent partiellement mes deux premières hypothèses et vont également dans le sens de la troisième. Le bruit tend à diminuer avec l'éloignement des routes de 6 m et des routes de transit, mais les corrélations obtenues restent limitées.

Je retiens donc uniquement les distances logarithmiques à ces deux catégories de routes pour la suite de la modélisation.

### 3.3 Choix du modèle

| Modèle | Exactitude | F1-score |
|---|---:|---:|
| Modèle naïf | 25,6 % | 0,136 |
| Régression logistique | 41,7 % | 0,414 |
| Forêt aléatoire | 39,5 % | 0,393 |

Les deux modèles obtiennent de meilleurs résultats que le modèle naïf. La régression logistique présente une exactitude légèrement supérieure à celle de la forêt aléatoire, mais leurs performances restent limitées.

La principale difficulté concerne la classe de bruit moyen, pour laquelle la régression logistique identifie correctement seulement 8 des 103 observations du jeu de test.

### 3.4 Prédictions spatiales

![Comparaison des classes de bruit de référence et prédites](img/carte_bruit_vevey_final.png)

*Figure 3: Comparaison des classes de bruit routier nocturne de référence et des classes prédites par la régression logistique.*

Malgré une exactitude de 41,7 % sur le jeu de test, je trouve intéressant de constater que le modèle parvient à reproduire certaines structures spatiales avec seulement deux variables explicatives.

On retrouve notamment les niveaux de bruit élevés le long du grand axe routier traversant la ville d'est en ouest, ainsi que le long de celui reliant le centre au nord de la commune.

Cependant, certaines différences restent importantes. Le bruit est notamment sous-estimé au nord de Vevey, tandis que la classe de bruit moyen est peu représentée sur la carte des prédictions.

La distance aux routes permet donc d'expliquer une partie de la répartition spatiale du bruit routier nocturne, sans toutefois représenter l'ensemble de sa variabilité.

## 4. Incertitudes et limites

### 4.1 Incertitudes de mesure

Les données utilisées présentent différentes précisions géométriques, allant de 0,2 à 1,5 m pour le réseau routier et de 20 à 60 m pour les limites communales. Ces dernières peuvent notamment influencer les résultats en bordure de la commune.

Le raster du bruit routier nocturne possède une résolution de 10 m, mais son incertitude acoustique n'est pas précisément quantifiée dans les informations dont je dispose. De plus, les données de bruit datent de 2021, tandis que les données vectorielles datent de 2026.

### 4.2 Incertitudes d'estimation

| Modèle | Exactitude | Intervalle de confiance à 95 % |
|---|---:|---:|
| Régression logistique | 41,7 % | [28,4 % ; 50,7 %] |
| Forêt aléatoire | 39,5 % | [19,2 % ; 56,1 %] |

L'intervalle de confiance de la différence d'exactitude entre les deux modèles est compris entre −10,4 et +14,6 points de pourcentage. Comme cet intervalle contient zéro, je ne peux pas conclure que l'un des modèles est significativement meilleur que l'autre. Je choisi de conserver la régression logistique.

Ces intervalles restent relativement larges, ce qui peut notamment s'expliquer par le faible nombre de blocs spatiaux dans le jeu de test.

### 4.3 Incertitudes de visualisation

Le passage d'une résolution de 10 m à une grille de 50 m entraîne une perte d'information. Les différences de bruit à l'intérieur d'une même cellule ne sont plus visibles sur la carte finale.

L'écart-type du bruit à l'intérieur des cellules est en moyenne de 2,93 dB(A) et atteint au maximum 11,49 dB(A). Ces valeurs montrent que certaines cellules peuvent contenir des niveaux de bruit très différents, alors qu'elles sont représentées par une seule classe.

### 4.4 Limites du modèle

![Répartition spatiale des résidus](img/carte_residus.png)

*Figure 4: Répartition spatiale des résidus de la régression logistique sur le jeu de test. Le calcul du résidu est : classe de référence - classe moyenne prédit. Bleu : surestimation du bruit routier nocturne par le modèle. Rouge : sous-estimation du bruit routier nocturne par le modèle. Blanc : faible écart entre la classe de référence et la classe moyenne prédite.*

La carte des résidus montre que les erreurs ne sont pas réparties uniformément sur le territoire.

La sous-estimation du bruit au nord de Vevey pourrait notamment s'expliquer par la présence de l'autoroute, qui n'est pas intégrée au modèle. Il serait donc intéressant d'étendre la sélection du réseau routier au-delà des limites communales.

L'intégration des bâtiments, de l'intensité du trafic et de la vitesse des véhicules permettrait également de mieux représenter la propagation et les niveaux du bruit routier nocturne.

## 5. Conclusion

Les résultats de cette recherche montrent que la distance aux routes, notamment aux routes de 6 m et aux routes de transit, permet d'expliquer une partie de la répartition spatiale du bruit routier nocturne à Vevey. La transformation logarithmique améliore cette relation.

Avec seulement deux variables explicatives, la régression logistique parvient à reproduire certaines structures spatiales du bruit. Cependant, son exactitude de 41,7 % montre que la distance aux routes ne suffit pas à elle seule pour prédire précisément les niveaux de bruit.

Ce projet constitue néanmoins une première approche intéressante pour identifier les secteurs qui mériteraient des analyses plus approfondies, notamment dans une perspective d'aménagement urbain et d'amélioration du cadre de vie des habitants.

## Téléchargement des données et reproductibilité

L'ensemble des données, le notebook Python, le schéma de
prétraitements et les instructions permettant de reproduire
ce projet sont disponibles dans le dossier ci-dessous.

[Lien vers le dossier complet du projet (.zip)](https://unils-my.sharepoint.com/:u:/r/personal/jil_cuenoud_unil_ch/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fjil%5Fcuenoud%5Funil%5Fch%2FDocuments%2FCuenoud%5FJil%5Fprojet%2Ezip&parent=%2Fpersonal%2Fjil%5Fcuenoud%5Funil%5Fch%2FDocuments&share=cQqlcmUTiIlOSIzfKPu%2DWo2GEgUDzN7SHED9ZJRO8KzO1AnAyw)

## Utilisation d'intelligence artificielle

Pour ce projet j'ai utilisé Chatgpt de cette façon: niveau minimal pour la recherche et la compréhension, collaboratif pour la programmation et la rédaction, et ponctuel pour la correction, selon la grille de l'UNIL.

## Annexe: Chaîne de prétraitements

![Schéma de la chaîne de prétraitements](img/chaine_pretraitements_total.png)

