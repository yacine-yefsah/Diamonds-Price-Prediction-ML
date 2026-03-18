# Diamonds Price Prediction — Machine Learning

## Contexte

Ce projet analyse les caracteristiques physiques et qualitatives de plus de 50 000 diamants pour predire leur prix de marche. Il a ete realise dans le cadre du Master 1 Statistique Appliquee (SAAD) a l'Universite de Caen Normandie.

## Objectifs

- Analyser les distributions et correlations entre les caracteristiques des diamants
- Preparer et encoder les variables categorielle pour la modelisation
- Construire un modele de regression capable de predire le prix avec precision
- Identifier les variables les plus influentes sur le prix

## Stack Technique

| Outil | Usage |
|---|---|
| Python | Langage principal |
| Pandas | Manipulation des donnees |
| Seaborn / Matplotlib | Visualisation et EDA |
| Scikit-Learn | Modelisation et evaluation |

## Structure du Projet
```
Diamonds-Price-Prediction-ML/
├── README.md
└── diamonds_price_prediction_ml.ipynb   # Notebook complet EDA + Modelisation
```

## Donnees

Le dataset contient 53 940 diamants avec les variables suivantes :

| Variable | Type | Description |
|---|---|---|
| carat | Numerique | Poids du diamant |
| cut | Categorielle | Qualite de la taille (Fair a Ideal) |
| color | Categorielle | Couleur (D a J) |
| clarity | Categorielle | Clarte (I1 a IF) |
| depth | Numerique | Profondeur totale en % |
| table | Numerique | Largeur du dessus en % |
| x, y, z | Numerique | Dimensions en mm |
| price | Numerique | Prix en USD (variable cible) |

## Methodologie

**1 — Analyse Exploratoire (EDA)**
Visualisation des distributions de prix, analyse des correlations entre le carat et le prix, etude de l'impact de la qualite de taille, couleur et clarte sur les prix.

**2 — Preprocessing**
Encodage One-Hot des variables categorielle (cut, color, clarity). Pas de valeurs manquantes dans ce dataset.

**3 — Modelisation**
Entrainement d'un Random Forest Regressor pour capturer les relations non-lineaires entre les variables. Split 80/20 train/test.

## Resultats

| Metrique | Valeur |
|---|---|
| R² | 0.9805 |
| RMSE | 556.67 USD |

Le modele explique 98% de la variance du prix des diamants.

## Insights Principaux

- Le carat est le predicteur numero 1 du prix
- L'interaction entre la clarte et la couleur definit les prix premium
- Les diamants de qualite Ideal avec une clarte IF atteignent des prix exponentiellement superieurs

## Auteur

Yacine Yefsah — Master 1 Statistique Appliquee, Universite de Caen Normandie
