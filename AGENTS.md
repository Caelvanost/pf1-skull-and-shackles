# AGENTS.md — PF1 Skull & Shackles

Ce fichier est le point d'entrée obligatoire pour tout agent ou développeur travaillant sur ce dépôt.

## Projet

**PF1 — Skull & Shackles** est un module Foundry VTT pour **Foundry v13** et le système **Pathfinder 1 (PF1) v11.11**. Il automatise et assiste les mécaniques de campagne navale Skull & Shackles : navigation, combat naval, navires, équipage, abordages, réputation, flotte, vie à bord, outils de campagne et multijoueur.

Le module s'appuie sur les Actors PF1 de type `Vehicle`. L'automatisation générique des corps d'eau a été extraite dans **PF1 Waters** depuis la v1.26.0.

## Règles permanentes

1. Toujours raisonner à partir des règles **Pathfinder 1re édition**.
2. Pour une règle de jeu, privilégier les sources du projet ; à défaut, consulter une source PF1 fiable telle que `pathfinder-fr.org`. Ne pas inventer une règle manquante.
3. Cible technique : **Foundry VTT v13** et **PF1 v11.11**.
4. Préserver les fonctionnalités existantes et limiter les changements au périmètre demandé.
5. Ne pas déplacer, renommer ou supprimer un fichier source sans justification technique claire.
6. Ne jamais réécrire l'historique Git ni effectuer de push forcé.
7. Ne jamais versionner de secret, jeton, mot de passe, fichier d'authentification ChatGPT/Codex ou contenu privé.
8. Ne pas intégrer aveuglément un dossier `.codex`, `.chatgpt` ou équivalent.
9. Toute règle maison doit être explicitement identifiée comme telle dans l'interface et/ou la documentation.
10. Lorsqu'une automatisation dépend d'un autre module du même écosystème, respecter les responsabilités documentées dans [docs/DECISIONS.md](docs/DECISIONS.md).

## Scripts d'objets PF1

Dans l'environnement de jeu utilisé pour ce projet, les objets peuvent appeler des scripts dans trois sections :

- **Utilisation** : exécuté lorsque l'action de l'objet est utilisée ; la variable tableau `attacks` est disponible.
- **Après Utilisation** : exécuté après résolution de l'action.
- **Basculer** : exécuté lors de l'activation/désactivation ; la variable `state` est disponible.

Quand un script d'objet est modifié, toujours fournir le **script complet prêt à copier-coller**, jamais uniquement un extrait ou un diff.

## Modules associés

- `pf1-automation-engine` : automatisations PF1 générales ; notamment propriétaire du choix de type de mouvement quand cette responsabilité lui est attribuée.
- `pf1-waters` : gestion générique des Regions aquatiques, profondeurs, fonds, immersion, nage et API aquatique.
- `pf1-firearms-and-reload` et `pf1-settlements` : autres modules du même écosystème ; ne pas créer de dépendance implicite sans décision explicite.

Voir [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) et [docs/DECISIONS.md](docs/DECISIONS.md).

## Début de session

Avant de commencer une tâche :

1. Lire ce fichier.
2. Lire [docs/STATUS.md](docs/STATUS.md).
3. Lire [docs/HANDOVER.md](docs/HANDOVER.md).
4. Consulter [docs/INDEX.md](docs/INDEX.md).
5. Lire les sections pertinentes de la documentation.
6. Vérifier l'état du dépôt Git.
7. Identifier les éventuelles modifications locales.
8. Examiner les contraintes et décisions existantes avant de modifier le code.

Si l'environnement ne permet pas de lire l'état local ou une mémoire externe, le signaler explicitement et ne pas supposer qu'il est propre.

## Pendant le développement

- Respecter les décisions déjà validées.
- Préserver les fonctionnalités existantes.
- Éviter les modifications sans rapport avec la demande.
- Documenter les nouvelles décisions importantes.
- Consigner les erreurs significatives et leurs solutions.
- Identifier les risques de régression.
- Mettre à jour la documentation concernée lorsque le comportement évolue.
- Ne pas répéter une approche précédemment rejetée sans justification.
- Distinguer comportement officiel PF1, interprétation de campagne et règle maison.
- Ne pas modifier `TokenDocument.movementAction` depuis Skull & Shackles pour la logique aquatique ; la gestion générique de l'eau appartient à PF1 Waters depuis la v1.26.0.

## Vérifications minimales

Le dépôt n'utilise actuellement ni npm ni bundler. Les vérifications automatisées existantes sont principalement syntaxiques et de packaging.

Exemples locaux :

```powershell
Get-ChildItem scripts -Filter '*.mjs' | ForEach-Object { node --check $_.FullName }
python -m json.tool module.json > $null
python -m json.tool lang/fr.json > $null
.\build_release.ps1
```

Sous shell POSIX :

```bash
for f in scripts/*.mjs; do node --check "$f" || exit 1; done
python -m json.tool module.json >/dev/null
python -m json.tool lang/fr.json >/dev/null
```

Le workflow `.github/workflows/publish-release.yml` refait ces vérifications, construit le ZIP et publie la release lorsqu'un changement de `module.json` arrive sur `main`.

Voir [docs/TESTING.md](docs/TESTING.md).

## Git, version et publication

- La branche stable est `main`.
- Une modification publiée du module doit avoir une version cohérente dans `module.json`.
- Le champ `download` doit pointer vers l'asset de la release correspondante.
- Le workflow de publication crée ou met à jour la release GitHub.
- Supprimer les branches de développement devenues inutiles après intégration.
- Ne pas supprimer une branche ou un fichier historique utile sans justification.
- Les commits et pushes doivent être liés à une demande explicite ou à une consigne permanente du propriétaire du projet.

## Fin de session

Avant de considérer une tâche comme terminée :

1. Vérifier les modifications effectuées.
2. Exécuter les tests pertinents lorsque possible.
3. Mettre à jour [docs/STATUS.md](docs/STATUS.md).
4. Mettre à jour [docs/HANDOVER.md](docs/HANDOVER.md).
5. Mettre à jour [docs/MEMORY.md](docs/MEMORY.md) si de nouvelles connaissances durables ont été acquises.
6. Mettre à jour [docs/DECISIONS.md](docs/DECISIONS.md) si une décision importante a été prise.
7. Mettre à jour [docs/KNOWN_ISSUES.md](docs/KNOWN_ISSUES.md) si un problème a été identifié ou résolu.
8. Mettre à jour [docs/ROADMAP.md](docs/ROADMAP.md) si les priorités évoluent.
9. Mettre à jour les spécifications et la documentation technique concernées.
10. Mettre à jour `CHANGELOG.md` lorsque pertinent.
11. Fournir un bilan des modifications et des vérifications effectuées.

La documentation fait partie du produit de développement. Elle n'est pas facultative.
