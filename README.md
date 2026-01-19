# 💎 Diamonds Price Prediction - Machine Learning

## 📌 Description du Projet
Ce projet analyse les caractéristiques physiques et qualitatives de plus de 50 000 diamants pour prédire leur prix de marché. Il s'agit d'un projet de **Régression Avancée** réalisé dans le cadre de mon Master 1 Statistique Appliquée (SAAD) à l'Université de Caen Normandie.

## 🛠️ Stack Technique
* **Langage :** Python
* **Librairies :** Pandas, Seaborn (EDA), Scikit-Learn (Modeling)
* **Algorithme :** Random Forest Regressor

## 📊 Étapes Clés de l'Analyse
1. **Exploratory Data Analysis (EDA) :** Visualisation des distributions de prix et des corrélations (Carat, Dimensions).
2. **Preprocessing :** Encodage des variables catégorielles (*Cut, Color, Clarity*) via One-Hot Encoding pour intégrer les critères de qualité au modèle.
3. **Modélisation :** Entraînement d'une forêt aléatoire pour capturer les relations non-linéaires entre les variables.

## 📈 Résultats du Modèle
* **Score R² : 0.9805** (Le modèle explique 98% de la variance du prix).
* **RMSE : 556.67 $** (Erreur moyenne résiduelle).
* **Insight principal :** Le poids (carat) est le prédicteur n°1, mais l'interaction avec la clarté et la couleur est ce qui définit les prix premium.

## 🚀 Installation & Usage
1. Cloner le repo : `git clone https://github.com/ton-pseudo/Diamonds-ML.git`
2. Lancer le notebook sur Google Colab ou Jupyter.
3. Les données sont chargées automatiquement via Seaborn : `sns.load_dataset('diamonds')`.

---
*Projet réalisé par Yacine YEFSAH - Étudiant en M1 SAAD, Université de Caen Normandie.*
