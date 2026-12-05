# Feuille de route

## Principes

Cette feuille distingue :

- **Demandé** : exprimé explicitement par le propriétaire.
- **Dette / nécessaire** : nécessaire pour la fiabilité du projet.
- **Suggestion** : amélioration proposée mais non validée.

## Court terme

### RDM-001 — Maintenir la mémoire documentaire
- **Type** : demandé.
- **Priorité** : haute.
- **Objectif** : intégrer la mise à jour de `STATUS`, `HANDOVER`, `MEMORY`, `DECISIONS` et `KNOWN_ISSUES` au cycle normal de développement.
- **Validation** : chaque évolution fonctionnelle met à jour les documents concernés.

### RDM-002 — Vérifier l'intégration courante avec PF1 Waters
- **Type** : dette / nécessaire.
- **Priorité** : haute si une fonctionnalité aquatique est modifiée.
- **Contexte** : Skull & Shackles v1.26.0 recommande PF1 Waters, observé en v1.6.1 au 2026-12-06.
- **Validation** : tests manuels du pont legacy et du fonctionnement du module avec/without PF1 Waters.
- **Remarque** : ne pas réimplémenter l'eau dans ce dépôt.

### RDM-003 — Clarifier le double numéro de changelog 1.22.0
- **Type** : dette documentaire.
- **Priorité** : faible.
- **Décision requise** : choisir si l'une des deux entrées doit être annotée comme étape intermédiaire. Ne pas renuméroter rétroactivement sans décision.

### RDM-004 — Revoir le workflow bootstrap
- **Type** : dette / suggestion.
- **Priorité** : faible.
- **Contexte** : `bootstrap.yml` dépend de `.bootstrap/READY`, absent de la branche courante ; il semble historique.
- **Validation** : confirmer qu'il n'est plus utile avant suppression.

## Moyen terme

### RDM-005 — Ajouter une validation comportementale automatisée
- **Type** : suggestion.
- **Problème** : la CI actuelle valide surtout syntaxe, JSON et packaging.
- **Pistes** :
  - tests unitaires des fonctions pures de `*-data.mjs` ;
  - fixtures minimalistes pour les calculs de navigation, réputation, flotte et pertes ;
  - tests de non-régression des normaliseurs.
- **Prérequis** : choisir un environnement de test compatible ESM/Foundry sans alourdir le module runtime.

### RDM-006 — Réduire les contrôleurs très volumineux
- **Type** : suggestion.
- **Cibles potentielles** : `ship-controller.mjs` et `boarding-controller.mjs`.
- **Contrainte** : aucun refactor massif sans besoin fonctionnel ou tests suffisants.

### RDM-007 — Renforcer l'i18n
- **Type** : suggestion.
- **Contexte** : l'UI contient beaucoup de chaînes françaises directement dans le code ; `lang/fr.json` est très petit.
- **Validation** : migration progressive seulement si une localisation réelle est souhaitée.

## Long terme

### RDM-008 — Stabiliser les API inter-modules
- **Type** : suggestion.
- **Modules** : Skull & Shackles, PF1 Waters, PF1 Automation Engine.
- **Objectif** : documenter des contrats d'API versionnés pour réduire les bridges legacy.

### RDM-009 — Documentation des règles par source
- **Type** : suggestion.
- **Objectif** : pour chaque sous-système, lier les règles implémentées à leur source PF1/campagne et identifier les règles maison.
- **Contrainte** : ne pas reproduire de contenu protégé intégral ; utiliser références et résumés.

## Fonctionnalités reportées / abandonnées

- Réintroduire la gestion générique des corps d'eau dans Skull & Shackles : **abandonné/remplacé** par PF1 Waters depuis v1.26.0.
- Imposer `movementAction = "swim"` depuis Skull & Shackles : **abandonné** depuis v1.24.2.
- Effet de nage personnalisé : **abandonné** au profit du statut PF1 natif.
