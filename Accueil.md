Bienvenue dans Gestion-notes

Présentation du projet

Gestion-notes est une application développée en Python permettant de traiter les résultats scolaires d’une promotion à partir d’un fichier CSV.

Elle permet notamment de calculer :
Elle permet aussi de gérer les étudiants et leurs notes depuis un menu interactif au clavier. Les ajouts, modifications et suppressions validés sont enregistrés immédiatement dans le fichier CSV.

Pour ouvrir le menu :

```bash
python -m gestion_notes donnees/mes-notes.csv --gerer
```

La commande de calcul classique reste disponible sans `--gerer`.

* Les moyennes des étudiants.
* Les mentions obtenues.
* Le classement de la promotion.

Équipe du projet

Le projet Gestion-notes est réalisé par une équipe de cinq membres ayant des responsabilités complémentaires.

NOM           GitHub             Rôle
Borel      haibonwa-borel     Lead, setup, release
Alan       Alan-ESM           Hooks Git, CONTRIBUTING
Tiako      Tiako123           Développement Python
Josais     JosaisMelvin       GitHub Actions
Boukari    BoukariRayan       Wiki, site, Projects


Objectifs du projet

* Faciliter le traitement des notes.
* Automatiser le calcul des moyennes.
* Déterminer les mentions et le classement.
* Améliorer la collaboration entre les membres grâce à Git et GitHub.

Technologies utilisées

* Python : langage de programmation principal.
* Git : gestion des versions du code.
* GitHub : hébergement du dépôt et travail collaboratif.
* Pytest : exécution des tests.
* Ruff : vérification de la qualité du code.

Organisation du dépôt

* gestion_notes/ : code source de l’application.
* tests/ : tests du projet.
* donnees/ : fichiers CSV d’exemple.
* site/ : fichiers du site du projet.
* outils/ : scripts d’automatisation.

Documentation

Consultez les autres pages du Wiki pour découvrir les instructions d’installation, les conventions de travail et le suivi des incidents.
