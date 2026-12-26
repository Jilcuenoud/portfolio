# README - Modèle de portfolio
# Analyse spatiale du bruit routier nocturne à Vevey

Auteure : Jil Cuenoud
Université de Lausanne, Géoinformatique II
Semestre d'automne 2026

## Description du projet

Ce projet étudie dans quelle mesure la distance aux différentes
catégories de routes permet d'expliquer et de prédire la
répartition spatiale du bruit routier nocturne dans la commune
de Vevey.

## Contenu du dossier

- Projet_Vevey_final.gpkg : données sources vectorielles,
  couches intermédiaires et résultats.
- laerm-strassenlaerm_nacht_2056.tif : raster du bruit
  routier nocturne.
- QGIS_projet_vevey_finale.ipynb : notebook maître.
- chaine_pretraitements_total.png : schéma de la chaîne
  de prétraitements.
- README.md : description du projet et instructions.

## Reproduire le projet

1. Télécharger et décompresser le dossier.
2. Ouvrir QGIS_projet_vevey_finale.ipynb dans Google Colab.
3. Importer le GeoPackage, le raster et le fichier PNG
   dans les fichiers de Google Colab.
4. Vérifier le chemin path_colab (par défaut : /content/).
5. Exécuter l'ensemble des cellules dans l'ordre.

Les couches intermédiaires et les résultats sont enregistrés
dans le GeoPackage lors de l'exécution.

## Environnement d'exécution

Le projet est réalisé en Python dans Google Colab.

Bibliothèques principales utilisées :
- NumPy
- Pandas
- GeoPandas
- Rasterio
- Shapely
- Matplotlib
- Scikit-learn
- IPython

La graine aléatoire utilisée est SEED = 42.

## Sources des géodonnées

### Limites communales

- Fournisseur : swisstopo
- Produit : swissTLMRegio 2026
- Couche : swisstlmregio_hoheitsgebiet
- Type : vecteur, polygones
- Téléchargement : 08.11.2026
- Précision géométrique : 20 à 60 m
- Source : https://www.swisstopo.admin.ch/fr/modele-du-territoire-swisstlmregio

### Réseau routier

- Fournisseur : swisstopo
- Produit : swissTLM3D 2026
- Couche : tlm_strassen_strasse
- Type : vecteur, lignes
- Téléchargement : 07.11.2026
- Précision géométrique : 0,2 à 1,5 m
- Source : https://www.swisstopo.admin.ch/de/landschaftsmodell-swisstlm3d

### Bruit routier nocturne

- Fournisseur : OFEV
- Produit : sonBASE, état 2021
- Type : raster GeoTIFF, bande 1
- Téléchargement : 01.11.2026
- Résolution spatiale : 10 × 10 m
- Unité : dB(A)
- Source : https://www.bafu.admin.ch/fr/bruit-donnees-sig

Toutes les données utilisent le système de coordonnées
CH1903+ / LV95 (EPSG:2056).

Les conditions de réutilisation des données sont celles
indiquées par leurs fournisseurs respectifs.

## Préparation initiale des données

Afin de limiter la taille du dossier, les données vectorielles
ont été préalablement découpées selon la zone d'étude dans QGIS.

Les traitements suivants sont entièrement réalisés en Python
dans le notebook.


