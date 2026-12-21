# Empoisonnement des données d'entraînement en cybersécurité

## Présentation

Projet de Machine Learning consacré à l'étude de la robustesse
des détecteurs d'intrusion face au Data Poisoning.

## Dataset

UNSW-NB15 :
https://research.unsw.edu.au/projects/unsw-nb15-dataset

Les données brutes ne sont pas incluses dans ce dépôt.

## Modèles utilisés

- Logistic Regression
- Random Forest
- XGBoost

## Attaques étudiées

- Random Label Flipping
- Targeted Label Flipping
- Data Injection

Taux de contamination : 0 %, 1 %, 2 %, 5 % et 10 %.

## Défenses évaluées

- k-Nearest Neighbors
- Filtrage par validation croisée
- Isolation Forest

## Résultats principaux

| Modèle | Rappel sans attaque | Rappel après inversion ciblée à 10 % |
|---|---:|---:|
| Logistic Regression | 93,24 % | 68,35 % |
| XGBoost | 89,94 % | 73,35 % |

78 expériences de contamination et 36 évaluations des
défenses ont été réalisées sur le jeu de test avec trois graines.

## Reproduction du projet

1. Télécharger les fichiers UNSW_NB15_training-set.csv et
   UNSW_NB15_testing-set.csv.
2. Les placer dans le dossier unsw de Google Drive (MyDrive/unsw).
3. Ouvrir le notebook empoisonnement_ml_cybersecurite.ipynb
   dans Google Colab.
4. Connecter Google Drive.
5. Exécuter les cellules dans l'ordre.

Les réglages sont effectués sur les données d'entraînement
et de validation. Le test est réservé à l'évaluation finale.

## Cadre éthique

Les attaques sont simulées exclusivement sur des données
publiques, dans un environnement contrôlé, à des fins
pédagogiques et défensives.
