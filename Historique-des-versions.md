# Évolution des versions : v1.0.0 à v1.4.0

Cette page résume les changements présents entre les tags publiés `v1.0.0` et `v1.4.0`. La version `v1.3.0` est l’étape intermédiaire.

## v1.0.0 — version de départ

L’application lit un fichier CSV et calcule les moyennes simples, les mentions et le classement. Elle peut aussi exporter le classement. Les données sont fournies dans le fichier avant le lancement; l’application ne propose pas encore de menu pour les modifier.

## Changements de v1.0.0 à v1.3.0

### Gestion réelle des notes

- Ajout d’un menu interactif lancé avec `--gerer`.
- Consultation, ajout, modification et suppression d’étudiants.
- Sauvegarde immédiate des modifications dans le CSV sélectionné; création du fichier au premier ajout s’il n’existe pas.
- Refus des noms vides ou en double et des notes hors de l’intervalle 0–20.

### Calculs et lecture des CSV

- Ajout des moyennes pondérées avec l’option `--pondere` et des coefficients strictement positifs (`note:coefficient`).
- Lecture du séparateur `;`, des commentaires CSV et des décimales avec virgule ou point.
- Messages d’erreur plus précis pour les notes et les lignes invalides.
- Traitement explicite des listes de notes vides.
- Classement par moyenne décroissante; les ex æquo sont départagés par ordre alphabétique. Le classement peut aussi attribuer des rangs de compétition, par exemple `1, 1, 3`.
- Ajout de statistiques pour calculer la médiane et l’écart entre la meilleure et la moins bonne note.

### Site, documentation et qualité

- Refonte du site GitHub Pages, avec mise en page adaptée au téléphone, tableau défilant sur petit écran, focus clavier visible et contrastes renforcés.
- Ajout de tests couvrant notamment les validations, les ex æquo, les coefficients et le menu interactif.
- Automatisation CI avec Ruff, Pytest et contrôle du format des commits.
- Automatisation de pré-revue des pull requests avec GitHub Models; l’IA publie des suggestions, mais ne valide ni ne fusionne les PR.
- Documentation du projet dans le README et le Wiki, incluant l’installation et l’utilisation du menu de gestion.

## Changements de v1.3.0 à v1.4.0

- Les noms affichés dans le tableau de l’équipe deviennent des liens directs vers les profils GitHub correspondants.
- Le SHA court du commit n’est plus affiché dans le pied de page du site.
- Ajout d’une page dédiée à l’automatisation avec l’IA, qui explique le workflow de pré-revue, les données analysées et les limites de cette analyse.
- Publication de la version `v1.4.0` avec les distributions Python `.whl` et `.tar.gz`.

La version `v1.4.0` apporte surtout des améliorations au site et à sa documentation. Le moteur Python de gestion et de calcul des notes ne reçoit pas de nouvelle fonction métier par rapport à `v1.3.0`.

## Commandes principales

```bash
# Afficher le classement depuis un CSV
python -m gestion_notes donnees/exemple.csv

# Ouvrir le menu interactif et enregistrer dans un CSV
python -m gestion_notes donnees/mes-notes.csv --gerer

# Calculer des moyennes pondérées
python -m gestion_notes donnees/exemple.csv --pondere
```

Pour les détails d’utilisation, consulte [[Gestion-des-notes]].