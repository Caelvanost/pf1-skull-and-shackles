# Problèmes connus et limitations

## KI-001 — Double entrée de version 1.22.0

- **Statut** : ouvert, documentaire.
- **Gravité** : faible.
- **Description** : `CHANGELOG.md` contient deux titres `# 1.22.0` distincts : « Rotation libre des navires » et « Rotation libre des secteurs navals ».
- **Cause supposée** : deux étapes successives ont été documentées sous le même numéro.
- **Comportement attendu** : historique sans ambiguïté.
- **Contournement** : lire les deux entrées comme faisant partie de la même phase 1.22.
- **Solution déjà essayée** : aucune modification rétroactive ; la restructuration conserve l'historique.
- **Fichier** : `CHANGELOG.md`.

## KI-002 — README historiquement redondant

- **Statut** : en cours de réduction documentaire.
- **Gravité** : faible.
- **Symptôme** : sections « Nouveautés » répétées et instructions de migration anciennes au milieu de la documentation actuelle.
- **Cause** : croissance incrémentale du README au fil des versions.
- **Attendu** : README orienté état actuel ; historique dans `CHANGELOG.md`.
- **Risque** : perdre un détail qui n'existerait que dans le README.
- **Mesure** : lors de toute simplification, comparer avec le changelog et les docs avant suppression.

## KI-003 — Pas de tests comportementaux automatisés

- **Statut** : ouvert.
- **Gravité** : moyenne pour la maintenabilité, faible pour l'exécution immédiate.
- **Description** : la CI valide syntaxe, JSON et packaging mais ne simule pas Foundry/PF1.
- **Conséquence** : une régression logique peut passer `node --check`.
- **Contournement** : scénarios manuels documentés dans [TESTING.md](TESTING.md).
- **Solution proposée** : tests unitaires des fonctions pures des modules data.

## KI-004 — État local d'un développeur non visible à distance

- **Statut** : limitation permanente de l'audit distant.
- **Gravité** : potentiellement élevée avant une opération Git destructive.
- **Description** : un agent connecté uniquement à GitHub ne voit pas les fichiers modifiés/non suivis sur un poste local.
- **Attendu** : toujours exécuter `git status --short --branch` localement avant un rebase, nettoyage, suppression de branche ou remplacement de fichiers.
- **Contournement** : ne jamais supposer le worktree propre.

## KI-005 — Workflow bootstrap probablement historique

- **Statut** : à confirmer.
- **Gravité** : faible.
- **Description** : `.github/workflows/bootstrap.yml` ne s'exécute que si `.bootstrap/READY` est poussé ; ce dossier n'existe plus sur `main`.
- **Cause supposée** : mécanisme ayant servi à restaurer le dépôt depuis une archive initiale.
- **Risque** : suppression prématurée d'un outil encore voulu.
- **Action** : ne pas supprimer sans validation du propriétaire.

## KI-006 — Contrôleurs volumineux

- **Statut** : dette technique.
- **Gravité** : faible à moyenne.
- **Exemples** : `ship-controller.mjs`, `boarding-controller.mjs`.
- **Risque** : modifications difficiles à isoler et à tester.
- **Contournement** : changements ciblés ; logique pure dans les modules data.
- **Action** : refactor seulement avec tests ou besoin fonctionnel clair.

## KI-007 — i18n partielle

- **Statut** : limitation.
- **Gravité** : faible tant que l'usage reste francophone.
- **Description** : `lang/fr.json` est minimal alors que de nombreuses chaînes sont directement dans les scripts/templates.
- **Action** : ne pas entreprendre une migration massive sans besoin explicite.

## KI-008 — Bridge aquatique legacy dépendant de PF1 Waters

- **Statut** : connu/accepté.
- **Gravité** : moyenne pour les intégrations anciennes.
- **Description** : `waterAutomation` dans Skull & Shackles est désormais un Proxy. Sans PF1 Waters, il ne fournit pas l'ancien moteur géométrique.
- **Attendu** : les nouveaux consommateurs utilisent PF1 Waters directement.
- **Fichiers** : `scripts/main.mjs`, `module.json`.
- **Référence** : ADR-013.

## Problèmes résolus à conserver pour non-régression

### KR-001 — Skull & Shackles imposait le type de mouvement aquatique
- **Résolu** : v1.24.2.
- **Solution** : suppression de l'écriture/restauration de `movementAction`.
- **Prévention** : ne pas réintroduire cette responsabilité dans ce module.

### KR-002 — Effet de nage personnalisé redondant
- **Résolu** : v1.24.1.
- **Solution** : utiliser le statut PF1 natif « Nager » dans le moteur aquatique, désormais transféré à PF1 Waters.

### KR-003 — Secteurs visuels ne suivant pas correctement la rotation
- **Résolu** : v1.22.
- **Historique** : suppression temporaire en v1.21.1 puis réintroduction avec rotation réelle.
- **Prévention** : conserver la distinction rotation graphique/cap logique.
