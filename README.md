# Churn_Skills

TP : créer une application de prédiction du churn client avec deux skills complémentaires.

## Ressources

- `SKILL_besoin-vers-specification.md` : cadrage du besoin et rédaction des spécifications.
- `SKILL_frontend-design.md` : traduction française du skill de design frontend d’Anthropic.
- `LICENSE.txt` : licence du skill frontend-design.

Le fichier de données prévu est `customer_churn.csv`, dont la colonne cible est `Churn`. Son ajout à ce dépôt est en attente d’autorisation de publication.

## 1. Cadrer le besoin

> Lis et applique intégralement `SKILL_besoin-vers-specification.md`. Je souhaite créer une application permettant à une équipe métier d’identifier les clients susceptibles de résilier à partir du fichier `customer_churn.csv`. Commence par clarifier mon besoin.

Répondez aux questions de l’assistant, puis validez la synthèse pour obtenir `specifications.md`.

## 2. Développer l’application

> Lis les spécifications validées dans `specifications.md` et applique `SKILL_frontend-design.md` pour concevoir et développer l’interface. Réalise également le traitement des données et la prédiction nécessaires au parcours retenu. Explique comment lancer l’application.

Les skills sont fournis en Markdown à la racine : demandez explicitement à votre assistant de les lire. Le skill frontend ne prescrit pas de framework particulier.

## 3. Tester

> Teste les profils valides, les champs manquants et les valeurs invalides. Vérifie que le gestionnaire de compte vaut uniquement 0 ou 1 et que le nombre de sites est un entier. Vérifie la lisibilité des résultats et des erreurs en français.

Distinguez le fonctionnement de l’application de la qualité prédictive du modèle. Évaluez ce dernier sur des données séparées de l’entraînement.
