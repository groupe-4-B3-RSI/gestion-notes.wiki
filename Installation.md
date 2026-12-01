# Installation

## Prérequis

- Python 3.10 ou plus récent
- Git
- Un terminal de commandes

## Installer le projet

```bash
git clone https://github.com/groupe-4-B3-RSI/gestion-notes.git
cd gestion-notes
python -m venv .venv
```

Active l’environnement virtuel :

```bash
# Windows avec Git Bash
source .venv/Scripts/activate

# Linux ou macOS
source .venv/bin/activate
```

Installe l’application et les outils de développement :

```bash
pip install -e ".[dev]"
```

## Gérer les étudiants et leurs notes

Lance le menu interactif avec le chemin du fichier CSV à utiliser :

```bash
python -m gestion_notes donnees/mes-notes.csv --gerer
```

Le menu permet de consulter les étudiants, d’en ajouter, de modifier ou supprimer leurs notes et d’afficher le classement. Les changements sont sauvegardés automatiquement dans le CSV après chaque opération validée. Si le fichier n’existe pas, il est créé lors du premier ajout.

Saisis les notes séparées par des points-virgules, par exemple `12;14,5;16`. Les notes doivent être entre 0 et 20. Pour le détail, consulte [[Gestion-des-notes]].

## Calculer ou exporter un classement

```bash
python -m gestion_notes donnees/exemple.csv
python -m gestion_notes donnees/exemple.csv --export classement.csv
```

## Vérifier le projet

```bash
pytest
ruff check .
```
