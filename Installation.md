Guide d’installation de Gestion-notes

1. Prérequis

Avant d’installer le projet, il faut disposer de :

* Python 3 installé sur l’ordinateur.
* Git pour récupérer le dépôt.
* Un terminal de commandes.
* Une connexion Internet pour installer les dépendances.

2. Récupération du projet

Ouvrir un terminal et exécuter : git clone https://github.com/groupe-4-B3-RSI/gestion-notes.git

Entrer dans le dossier : cd gestion-notes

3. Création de l’environnement virtuel

Exécuter : python -m venv .venv

4. Activation de l’environnement virtuel

Sous Windows avec Git Bash : source .venv/Scripts/activate

Sous Linux ou macOS : source .venv/bin/activate

5. Installation des dépendances

Exécuter : pip install -e ".[dev]"

6. Lancement de l’application

Pour analyser le fichier CSV d’exemple : python -m gestion_notes donnees/exemple.csv

Pour exporter le classement : python -m gestion_notes donnees/exemple.csv --export classement.csv

7. Vérification du fonctionnement

Pour lancer les tests : pytest

Pour vérifier la qualité du code : ruff check .

8. Conclusion

Après ces étapes, le projet Gestion-notes est installé et prêt à être utilisé.