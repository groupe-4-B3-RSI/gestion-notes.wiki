Conventions de l’équipe

1. Objectif

Cette page définit les règles communes que les membres de l’équipe doivent respecter pendant le développement du projet Gestion-notes.

2. Organisation des branches Git

Nous utilisons les branches pour organiser le travail et éviter les modifications directes sur la branche principale.

* main : branche principale contenant les versions stables.
* feature/nom-fonctionnalite : développement d’une nouvelle fonctionnalité.
* fix/nom-correction : correction d’une erreur.
* docs/nom-documentation : modification de la documentation.

3. Conventions de commits

Les messages de commits doivent respecter le format suivant :

type(scope): description courte

Exemples :

* feat(notes): ajouter le calcul des moyennes
* fix(classement): corriger le tri des étudiants
* docs(readme): compléter la documentation
* test(notes): ajouter des tests de calcul

Types utilisés :

* feat : nouvelle fonctionnalité.
* fix : correction d’un problème.
* docs : documentation.
* test : tests.
* refactor : amélioration du code.
* chore : maintenance.

4. Pull Requests

Avant d’intégrer une modification dans main :

1. Créer une branche adaptée.
2. Effectuer les modifications nécessaires.
3. Tester le code.
4. Envoyer les modifications sur GitHub.
5. Ouvrir une Pull Request.
6. Faire vérifier le travail par un autre membre.
7. Corriger les remarques avant la fusion.

5. Qualité du code

* Utiliser des noms de variables explicites.
* Écrire un code lisible et organisé.
* Éviter les répétitions inutiles.
* Ajouter des commentaires lorsque cela est nécessaire.
* Vérifier le code avec Ruff.
* Exécuter les tests avec Pytest.

6. Communication

* Informer l’équipe de l’avancement des tâches.
* Signaler rapidement les difficultés rencontrées.
* Respecter les responsabilités attribuées.
* Utiliser GitHub Issues, Discussions et Projects pour assurer le suivi.

7. Conclusion

Le respect de ces conventions facilite la collaboration, améliore la qualité du code et garantit une meilleure organisation du projet.