# Contribuer à gestion-notes

## Branches (GitFlow)
- `main` : versions publiées.
- `develop` : intégration du travail en cours.
- `feature/<n>-<sujet>` et `fix/<n>-<sujet>` : créées depuis `develop`.
- `release/<version>` : de `develop` vers `main`, puis report dans `develop`.
- `hotfix/<version>` : de `main` vers `main`, puis report dans `develop`.

Aucun push direct sur `main` ni sur `develop`.

## Messages de commit
Format Conventional Commits : `type(portée): description`, la portée étant facultative.
Types : feat, fix, docs, style, refactor, test, chore, ci, build, perf, revert.
Exemple : `feat(notes): ajoute la mention Excellent`.
Un commit correspond à une seule modification logique.

## Pull requests et revues
- Base : `develop` (sauf release et hotfix).
- Écrire `Closes #<n>` dans la description.
- Tests et lint réussis : `pytest` et `ruff check .`.
- Au moins une approbation d'un autre membre.
- Le relecteur lit le diff, teste et commente.
- Signaler l'usage de l'IA et savoir expliquer chaque ligne.

## Hooks partagés
Après la fusion de l'issue #11, chaque membre active les hooks une fois :

    git config core.hooksPath .githooks

## Interdits
Pas de secret (`.env`, clé privée), de fichier généré ni de `git push --force`
sur une branche partagée.
