# Prédiction des prix des maisons par régression linéaire
## Description du projet

Ce projet a pour objectif de prédire le prix des maisons à partir de leurs caractéristiques à l'aide de modèles de régression linéaire en Python.
Il s'inscrit dans une démarche de data Analysis et Data Science , englobant toutes les étapes classiques : exploration des données, modélisation, évaluation et interprétation des résultats.

Le jeu de données utilisé est inspiré du Boston Housing Dataset , souvent employé pour l'apprentissage de la régression.

## Objectifs

Comprendre les facteurs influençant le prix des maisons

Construire des modèles de régression linéaire simple et multiple

Évaluer les performances des modèles à l'aide de métriques statistiques

Interpréter les coefficients pour identifier les variables les plus importantes

Analyser les résidus afin de vérifier la qualité du modèle

## Contenu du notebook

Le cahier est structuré selon les étapes suivantes :

Importation des bibliothèques
Utilisation des bibliothèques principales pour l'analyse de données, la visualisation et la modélisation.

Chargement de la base de données
Lecture du jeu de données contenant différentes variables explicatives liées aux logements et à leur environnement.

## Description des variables
Présentation des principales variables, par exemple :

CRIM : taux de criminalité par habitant

INDUS : proportion de surfaces non commerciales

CHAS : proximité de la rivière Charles

NOX : concentration d'oxydes d'azote

RM : nombre moyen de pièces par logement

etc.

## Analyse exploratoire des données (EDA)

Statistiques descriptives

Analyse des distributions

Détection des valeurs aberrantes

Traitement des valeurs aberrantes

Utilisation de la méthode IQR (méthode de Tukey)

Suppression des observations aberrantes lorsque cela est nécessaire pour améliorer la qualité du modèle

Modélisation

Régression linéaire simple

Régression linéaire multiple

Évaluation des performances
Calcul des métriques suivantes :

R²

MSE (Erreur quadratique moyenne)

RMSE (Root Mean Squared Error)

MAPE (Erreur moyenne absolue en pourcentage)

Analyse des résidus
Vérification des hypothèses du modèle et détection d'éventuels problèmes (non-linéarité, hétéroscédasticité).

Interprétation des résultats
Analyse des coefficients afin d'identifier les variables ayant le plus d'impact sur le prix des maisons.

## Technologies utilisées

Python

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

## Compétences mobilisées

Analyse exploratoire de données

Nettoyage et préparation des données

Régression linéaire

Évaluation de modèles prédictifs

Interprétation statistique

Visualisation des données

## Utilisation

Cloner le dépôt GitHub

Ouvrir le fichierprediction_maison.ipynb

Exécuter les cellules dans l'ordre pour reproduire l'analyse et les résultats
