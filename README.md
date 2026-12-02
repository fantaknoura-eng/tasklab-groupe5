# TaskLab TWIN2 — Projet fil rouge
Projet pédagogique Django pour les chapitres VIII à XII du Génie Logiciel.

## Installation
```bash
python -m venv .venv
# Windows PowerShell : .venv\\Scripts\\Activate.ps1
# Linux/macOS : source .venv/bin/activate
pip install -r requirements.txt
python manage.py makemigrations taches
python manage.py migrate
python manage.py runserver
```
Accès : http://127.0.0.1:8000/ ; admin : /admin/ (créer un superuser si besoin).

## Tests
`python manage.py test`

## Travail à réaliser
Voir le document TP associé. Ce starter est volontairement incomplet :
pas de filtre de statut, peu de tests, pas de version de livraison.
Ne jamais publier une clé SECRET_KEY de production ; DEBUG=False en production.

## Analyse du projet

TaskLab est une application Django de gestion de tâches, organisée autour de
l'application `taches`. Elle permet de créer, modifier et supprimer des tâches,
avec un statut et une priorité de 1 à 3. Les données sont stockées dans SQLite,
et les tâches sont également accessibles depuis l'administration Django.

Le projet dispose d'une configuration par variables d'environnement, d'une
migration initiale et d'un workflow GitHub Actions qui exécute les tests.
La validation locale confirme que `python manage.py check` ne signale aucun
problème et que les deux tests existants passent.

Les principales limites actuelles sont la couverture de tests réduite,
l'absence de filtre de statut, de recherche et de pagination, ainsi que
l'absence de comptes et de permissions propres aux utilisateurs. La valeur de
`SECRET_KEY` de repli est destinée au développement uniquement ; une clé
sécurisée doit être définie en production avec `DEBUG=False`.
