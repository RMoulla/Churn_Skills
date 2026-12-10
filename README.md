# Churn_Skills

TP : créer une application de prédiction du churn client avec l’IA générative et deux skills complémentaires.

## Objectif

Partir d’un besoin métier, rédiger des spécifications, puis développer et tester une application permettant à une équipe métier de saisir un profil client et d’obtenir une estimation du risque de résiliation.

## Ressources fournies

- `customer_churn.csv` : jeu de données pédagogique ; la cible est `Churn`.
- `.github/skills/besoin-vers-specification/SKILL.md` : entretien de cadrage et rédaction des spécifications.
- `.github/skills/frontend-design/SKILL.md` : traduction française du skill frontend-design d’Anthropic.
- `.github/skills/frontend-design/LICENSE.txt` : licence Apache 2.0 du skill frontend-design.

## Étape 1 — Ouvrir le projet

Clonez ce dépôt et ouvrez son dossier dans votre environnement de développement avec assistant IA. Vérifiez que le CSV et les deux dossiers de skills sont accessibles.

## Étape 2 — Cadrer le besoin

Dans le chat de l’assistant :

> Lis et applique intégralement `.github/skills/besoin-vers-specification/SKILL.md`. Je souhaite créer une application permettant à une équipe métier d’identifier les clients susceptibles de résilier à partir de `customer_churn.csv`. Commence par clarifier mon besoin.

Répondez aux questions, puis validez la synthèse. Le livrable attendu est `specifications.md`, avec le parcours utilisateur, les données, les règles de validation et les critères d’acceptation.

## Étape 3 — Examiner les données et préparer le modèle

> Examine `customer_churn.csv` à partir des spécifications validées. Explique la cible, les variables utilisables et les limites des données. Prépare un entraînement reproductible avec séparation des données d’entraînement et de test. Évite les fuites de données. Présente les métriques et leurs limites avant d’intégrer le modèle dans l’application.

Les champs métier envisagés sont `Age`, `Total_Purchase`, `Account_Manager`, `Years` et `Num_Sites`. Vérifiez leur pertinence. Les noms, adresses et entreprises ne sont pas nécessaires au formulaire de ce TP. N’inventez pas d’horizon de prédiction que les données ne permettent pas d’établir. Distinguez un score du modèle d’une probabilité calibrée.

## Étape 4 — Développer l’application

> Lis `specifications.md` et applique `.github/skills/frontend-design/SKILL.md` pour concevoir et développer l’interface. Intègre le modèle entraîné et les validations du formulaire. Respecte les contraintes techniques retenues. Fournis les dépendances et les commandes exactes pour lancer l’application.

Le skill frontend ne prescrit pas de framework. L’application doit permettre de renseigner un profil, lancer une prédiction, lire un résultat compréhensible et corriger une erreur de saisie.

## Étape 5 — Tester

> Teste l’application selon les critères d’acceptation. Vérifie les profils valides, les champs manquants, les valeurs non numériques et les valeurs hors limites. Vérifie que le gestionnaire de compte vaut uniquement 0 ou 1 et que le nombre de sites est un entier. Teste les erreurs de chargement du modèle et la lisibilité des messages en français. Rapporte les résultats observés et les anomalies.

Dans le navigateur, vérifiez également le recalcul après modification d’un profil, la conservation des saisies après erreur, la navigation au clavier et l’affichage sur petit écran. Distinguez la recette de l’application de l’évaluation du modèle.

## Livrables attendus

- Spécifications validées.
- Code de préparation des données et d’entraînement reproductible.
- Modèle sauvegardé et compte rendu d’évaluation sur les données de test.
- Application fonctionnelle avec formulaire, prédiction et gestion des erreurs.
- Dépendances et instructions de lancement.
- Résultats des tests et limites identifiées.
