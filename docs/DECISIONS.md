# Registre des décisions

Les décisions sont conservées même lorsqu'elles sont remplacées. Lorsque la justification historique exacte n'est pas connue, elle est indiquée comme non documentée plutôt que reconstruite.

## ADR-001 — Socle Foundry/PF1

- **Date** : connue par le dépôt, au plus tard v1.0.0.
- **Statut** : acceptée.
- **Contexte** : module spécifique à une campagne Pathfinder.
- **Décision** : cibler Foundry VTT v13 et le système PF1 ; le manifeste courant déclare PF1 minimum 11.0 et vérifié 11.11.
- **Conséquences** : utiliser les API Foundry v13 et les structures Actor/Vehicle PF1.
- **Références** : `module.json`, `scripts/main.mjs`.

## ADR-002 — Actor PF1 Vehicle comme support du navire

- **Date** : v1.0.0.
- **Statut** : acceptée.
- **Décision** : ne pas créer un type de document propriétaire ; enrichir les Actors PF1 `Vehicle` par flags et contrôleurs.
- **Justification** : le README et le code montrent une intégration directe aux Vehicle PF1.
- **Conséquences** : les données natives PF1 et les flags S&S coexistent.
- **Références** : `scripts/ship-data.mjs`, `scripts/ship-controller.mjs`.

## ADR-003 — Séparation controller/data/template

- **Date** : historique initial, date précise non documentée.
- **Statut** : acceptée.
- **Décision** : isoler la logique métier/normalisation dans `*-data.mjs`, l'UI dans `*-controller.mjs`, et la vue dans `templates/*.hbs`.
- **Conséquences** : pattern à conserver pour les nouveaux sous-systèmes.
- **Références** : majorité des fichiers dans `scripts/` et `templates/`.

## ADR-004 — Ne pas inventer les règles absentes des sources

- **Date** : principe historique confirmé dans les échanges et le code.
- **Statut** : acceptée.
- **Décision** : lorsqu'une source ne fournit pas une valeur, afficher l'absence ou demander une saisie plutôt que créer une valeur.
- **Exemple** : les voyages n'ont des préréglages que pour les navires explicitement sourcés.
- **Conséquences** : distinguer strictement règles officielles, extrapolations et règles maison.
- **Références** : `scripts/voyage-data.mjs`, README/changelog.

## ADR-005 — Case navale de 9 m / 30 ft

- **Date** : v1.2.0.
- **Statut** : acceptée.
- **Décision** : une case navale S&S représente 9 m / 30 ft et est convertie par rapport à l'échelle réelle de la scène.
- **Conséquences** : ne pas assimiler une case Foundry PF1 de 1,50 m à une case navale.
- **Références** : `NAVAL_SQUARE_FEET` dans `scripts/ship-data.mjs`, `naval-map-tools.mjs`.

## ADR-006 — Géométrie visuelle libre, cap logique conservé

- **Date** : 2026-11-11 environ, v1.22.
- **Statut** : acceptée.
- **Contexte** : les overlays de secteurs ne suivaient pas correctement la rotation réelle.
- **Décision** : rendre secteurs et déplacements visuels compatibles avec toute rotation du token, via `rotation - rotationOffset`, tout en gardant un cap logique cardinal pour les règles qui l'utilisent.
- **Alternative remplacée** : overlay uniquement cardinal ; une suppression temporaire avait eu lieu en v1.21.1.
- **Conséquences** : ne pas confondre axe graphique et cap de règles.
- **Références** : `scripts/naval-visuals.mjs`, `scripts/naval-map-tools.mjs`, changelog 1.21.1/1.22.0.

## ADR-007 — Autorité MJ pour les mutations multijoueurs

- **Date** : v1.8-v1.16.
- **Statut** : acceptée.
- **Décision** : permettre aux joueurs d'initier choix et jets, mais valider/muter l'état persistant côté MJ actif.
- **Mesures** : identifiants de requête, verrous, accusés, historique, annulation et resynchronisation.
- **Conséquences** : toute nouvelle action multijoueur doit respecter ce flux.
- **Références** : `multiplayer.mjs`, `multiplayer-state.mjs`, `life-multiplayer.mjs`.

## ADR-008 — Combat d'abordage hybride

- **Date** : v1.13.
- **Statut** : acceptée.
- **Décision** : les PJ et PNJ importants utilisent le combat PF1 normal ; un sous-système maison optionnel représente la mêlée des matelots en arrière-plan.
- **Alternative rejetée** : remplacer tout l'abordage par une résolution abstraite.
- **Conséquences** : les résultats abstraits ne doivent pas supplanter l'initiative et le combat PF1 des personnages importants.
- **Références** : `boarding-controller.mjs`, `boarding-data.mjs`.

## ADR-009 — Règles maison d'équipage explicitement identifiées

- **Date** : v1.13-v1.20.
- **Statut** : acceptée.
- **Décision** : combat abstrait, progression/cohésion, mutinerie abstraite, récupération et fatigue sont des aides maison optionnelles.
- **Conséquences** : documentation et UI doivent éviter de les présenter comme règles PF1 officielles.
- **Références** : changelog, `boarding-data.mjs`, `crew-development-data.mjs`, `crew-watch-data.mjs`.

## ADR-010 — Statut PF1 natif « Nager » plutôt qu'un effet personnalisé

- **Date** : 2026-11-22, v1.24.1.
- **Statut** : remplacée dans Skull & Shackles par ADR-013, mais le principe reste pertinent dans PF1 Waters.
- **Décision** : utiliser le statut PF1 natif « Nager » et supprimer l'icône personnalisée.
- **Références** : commits `fb6bdf790b`, `93dfdcf954`, `f5412d263d`, changelog 1.24.1.

## ADR-011 — Skull & Shackles ne pilote pas le movementAction aquatique

- **Date** : 2026-11-22, v1.24.2.
- **Statut** : remplacée/absorbée par ADR-013.
- **Contexte** : risque de conflit avec PF1 Automation Engine.
- **Décision** : supprimer les écritures/restaurations de `TokenDocument.movementAction`.
- **Conséquences** : répartition explicite des responsabilités.
- **Références** : commits `f0a38b2784`, `0ca4c71d45`.

## ADR-012 — Profondeur et appui sur le fond

- **Date** : 2026-11-22, v1.25.0.
- **Statut** : remplacée dans ce dépôt par ADR-013 ; transférée fonctionnellement vers PF1 Waters.
- **Décision** : une Region d'eau peut avoir une profondeur ; fond = surface - profondeur ; un token ne descend pas sous le fond et peut être immergé tout en ayant pied.
- **Références** : commit `b533497853`, changelog 1.25.0.

## ADR-013 — Extraction de l'eau générique vers PF1 Waters

- **Date** : 2026-11-22.
- **Statut** : acceptée.
- **Contexte** : la logique d'eau était générique et utile hors Skull & Shackles.
- **Problématique** : éviter duplication et couplage d'une mécanique transversale à un module de campagne.
- **Décision** : supprimer `scripts/water-regions.mjs` et transférer l'automatisation à `pf1-waters`.
- **Compatibilité** : conserver dans `main.mjs` un Proxy `LEGACY_WATER_BRIDGE`.
- **Conséquences** :
  - Skull & Shackles fonctionne sans PF1 Waters pour ses autres fonctions ;
  - les nouvelles intégrations aquatiques doivent cibler PF1 Waters ;
  - ne pas réimplémenter la géométrie aquatique ici.
- **Références** : commit `fca09414ce`, `module.json`, changelog 1.26.0.

## ADR-014 — Publication automatisée par modification du manifeste

- **Date** : historique du dépôt.
- **Statut** : acceptée.
- **Décision** : un changement de `module.json` sur `main` déclenche `publish-release.yml`.
- **Validation** : JSON, `node --check` sur tous les scripts, ZIP, cohérence du manifeste dans l'archive.
- **Conséquences** : le lien `download` doit correspondre exactement à la version.
- **Références** : `.github/workflows/publish-release.yml`, `build_release.ps1`.

## ADR-015 — Mémoire documentaire versionnée

- **Date** : 2026-12-06.
- **Statut** : acceptée.
- **Contexte** : le développement dépendait trop de mémoires de conversation non portables.
- **Décision** : introduire `AGENTS.md` et `docs/` comme source persistante de contexte, décisions, état, exigences, tests et passation.
- **Conséquences** : toute session future doit lire et mettre à jour cette documentation selon le protocole de `AGENTS.md`.
