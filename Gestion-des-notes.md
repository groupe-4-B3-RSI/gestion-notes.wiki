# Gestion des étudiants et des notes

## Ouvrir le menu

Depuis le dossier du projet, lance cette commande :

```bash
python -m gestion_notes donnees/mes-notes.csv --gerer
```

Tu peux remplacer `donnees/mes-notes.csv` par le chemin du fichier que tu veux gérer. Si ce fichier n’existe pas, il sera créé lors du premier ajout d’un étudiant.

## Actions disponibles

Le menu fonctionne au clavier :

1. Voir les étudiants et leurs notes.
2. Ajouter un étudiant et une ou plusieurs notes.
3. Remplacer la liste complète des notes d’un étudiant.
4. Supprimer un étudiant, après confirmation.
5. Afficher le classement et les mentions.
0. Quitter.

Entre les notes séparées par des points-virgules. La virgule ou le point peuvent servir de séparateur décimal : `12;14,5;16`.

## Enregistrement automatique

Après chaque ajout, modification ou suppression accepté, les données sont immédiatement sauvegardées dans le CSV indiqué. Il n’y a pas de commande supplémentaire à lancer pour enregistrer. Une saisie invalide est refusée et n’est pas sauvegardée.

Les notes doivent être comprises entre 0 et 20. Le fichier reste réutilisable avec les commandes de calcul et d’export :

```bash
python -m gestion_notes donnees/mes-notes.csv
python -m gestion_notes donnees/mes-notes.csv --export classement.csv
```

## Exemple de fichier CSV

```csv
# nom;notes sur 20
Aïcha;12;14,5;16
Malik;10;15;13
```
