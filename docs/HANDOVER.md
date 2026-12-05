# Passation pour un nouvel agent

## Contexte essentiel

Ce dépôt contient **PF1 — Skull & Shackles**, un module Foundry VTT v13 pour Pathfinder 1, centré sur les mécaniques navales et de campagne Skull & Shackles.

Le code actuel est déjà riche et organisé par sous-systèmes. Ne pas entreprendre de refactor global avant d'avoir lu :

1. [../AGENTS.md](../AGENTS.md)
2. [STATUS.md](STATUS.md)
3. [ARCHITECTURE.md](ARCHITECTURE.md)
4. [DECISIONS.md](DECISIONS.md)
5. le document spécialisé correspondant à la tâche.

## État lors de cette passation

Audit initial réalisé le **2026-12-06** sur la branche distante `main`.

Référence avant restructuration :

- version : **1.26.0** ;
- commit : `fca09414ce808fd4d52a620fe8d3b83e1bc60097` ;
- dernière évolution : extraction du moteur d'eau générique vers PF1 Waters ;
- dernière release vérifiée : v1.26.0, workflow GitHub réussi.

La restructuration documentaire a été fusionnée sur `main` en version **1.26.1** (commit `2678855514247fd5c357e351bff493002e607200`). Le workflow de publication v1.26.1 s'est terminé avec succès et la release a été publiée avec son ZIP. La branche distante `docs/persistent-project-memory` reste à supprimer manuellement, car le connecteur utilisé pendant la restructuration n'exposait aucune opération de suppression de branche.

## Priorités permanentes

- PF1 1re édition.
- Foundry v13 / PF1 11.11.
- Ne pas inventer de règle.
- Préserver le comportement existant.
- Distinguer règles officielles et règles maison.
- Mettre à jour la mémoire documentaire à la fin de chaque session.
- Ne pas réintroduire la logique générique des corps d'eau dans Skull & Shackles.

## Évolution aquatique récente à connaître

Historique :

1. v1.23 : Regions d'eau et flag underwater dans Skull & Shackles.
2. v1.24 : hauteur de nage et statut « Nager » ; abandon de la modification de `movementAction`.
3. v1.25 : profondeur et appui sur le fond.
4. v1.26 : extraction complète vers **PF1 Waters**.

Le fichier `scripts/water-regions.mjs` a été supprimé en v1.26.0. `scripts/main.mjs` expose seulement un bridge `waterAutomation`.

Ne pas développer une nouvelle fonction aquatique ici sans vérifier d'abord `pf1-waters`.

## Architecture à retenir

- `scripts/main.mjs` : bootstrap/hooks/API.
- `scripts/ship-data.mjs` : noyau naval partagé.
- `*-data.mjs` : état/normalisation/calculs.
- `*-controller.mjs` + template : UI.
- flags Foundry : persistence.
- `campaign-hud.mjs` + `multiplayer*.mjs` : HUD et réseau.
- `world-tools.mjs` : macros/aide rapide.
- `reference-packs.mjs` : compendiums.

## Points sensibles

### Multijoueur
Le MJ actif est l'autorité. Ne pas contourner les validations socket, audits, identifiants de requête et mécanismes de resynchronisation.

### Rotation
Le token peut être tourné librement pour le rendu. Certaines règles utilisent encore un cap cardinal logique.

### Abordage
Le sous-système d'équipage est maison et secondaire. Les personnages importants utilisent le combat PF1 normal.

### Persistence
Toujours passer par les normaliseurs existants avant de changer la forme d'un flag.

## Problèmes connus

Voir [KNOWN_ISSUES.md](KNOWN_ISSUES.md). Les plus importants pour une reprise :

- double entrée 1.22.0 dans le changelog ;
- absence de tests comportementaux automatisés ;
- workflow bootstrap historique ;
- impossibilité pour un audit GitHub de voir le worktree local d'un autre poste.

## Informations potentiellement manquantes

Cette passation **ne contient pas** :

- une éventuelle mémoire locale Codex non exposée ;
- les fichiers non commités présents sur une machine de développement ;
- les contenus complets des PDF Pathfinder non versionnés ;
- des tests manuels exécutés après v1.26.0, sauf s'ils sont documentés ailleurs.

Un nouvel agent doit signaler ces absences plutôt que les combler par hypothèse.

## Reprise immédiate

Au début d'une prochaine tâche :

```bash
git status --short --branch
git log -10 --oneline
```

Puis vérifier la version dans `module.json`, lire le changelog récent et cibler uniquement le sous-système concerné.

Si la tâche touche PF1 Waters ou PF1 Automation Engine, inspecter également leur version et leur code actuels avant modification.
