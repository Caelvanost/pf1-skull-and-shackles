# Architecture technique

## Vue d'ensemble

Le module est un module Foundry VTT **ES modules** sans bundler ni dépendance npm locale. Le manifeste charge uniquement :

```json
"esmodules": ["scripts/main.mjs"]
```

`scripts/main.mjs` importe ensuite les sous-systèmes et construit l'API publique.

```mermaid
flowchart TD
    Foundry[Foundry VTT v13 / PF1 v11.11]
    Main[scripts/main.mjs]
    Settings[scripts/settings.mjs]
    ShipData[scripts/ship-data.mjs]
    Controllers[Contrôleurs ApplicationV2]
    Data[Modules *-data.mjs]
    Templates[templates/*.hbs]
    Flags[Flags Actor / Scene]
    HUD[campaign-hud.mjs]
    MP[multiplayer*.mjs]
    Waters[PF1 Waters facultatif]
    PF1AE[PF1 Automation Engine]

    Foundry --> Main
    Main --> Settings
    Main --> ShipData
    Main --> Controllers
    Main --> HUD
    Main --> MP
    Controllers --> Data
    Controllers --> Templates
    Data --> Flags
    Main -. pont waterAutomation .-> Waters
    PF1AE -. intégrations .-> Main
    PF1AE -. eau .-> Waters
```

## Arborescence technique

- `scripts/` : logique applicative et métier.
- `templates/` : vues Handlebars des contrôleurs.
- `styles/skull-and-shackles.css` : style global.
- `macros/` : raccourcis vers l'API du module.
- `lang/fr.json` : fichier de langue minimal.
- `module.json` : manifeste Foundry.
- `build_release.ps1` : assemblage du ZIP.
- `.github/workflows/` : bootstrap historique et publication.
- `docs/` : documentation persistante de développement.

## Point d'entrée : scripts/main.mjs

Responsabilités vérifiées :

- enregistrement des settings au hook `init` ;
- exposition de `game.modules.get(MODULE_ID).api` ;
- ajout du bouton aux fiches Vehicle PF1 ;
- hooks de mise à jour Actors/Combat/Tokens/Canvas ;
- initialisation du HUD et du multijoueur ;
- orchestration des overlays navals ;
- pont de compatibilité aquatique vers PF1 Waters.

Le fichier importe la quasi-totalité des contrôleurs. Toute nouvelle fonctionnalité de premier niveau qui doit être exposée à l'API ou aux hooks aboutit généralement ici.

## Modèle controller / data / template

La convention dominante est :

```text
scripts/<feature>-controller.mjs
scripts/<feature>-data.mjs
templates/<feature>-controller.hbs
```

Le contrôleur gère l'UI et les interactions ; le module data contient constantes, normalisation, dérivations et persistence.

### Sous-systèmes

| Domaine | Contrôleur principal | Données / auxiliaires |
|---|---|---|
| Passerelle | `dashboard-controller.mjs` | `ship-data.mjs` + agrégation |
| Navire/combat naval | `ship-controller.mjs` | `ship-data.mjs`, `ship-damage.mjs` |
| Carte navale | `naval-map-controller.mjs` | `naval-map-tools.mjs`, `naval-visuals.mjs` |
| Dangers/Régate | `hazards-controller.mjs` | `hazards-data.mjs` |
| Améliorations | `ship-improvements-controller.mjs` | `ship-improvements-data.mjs` |
| Voyages/Poursuites | `voyage-controller.mjs` | `voyage-data.mjs` |
| Piraterie/Prises | `piracy-controller.mjs` | `piracy-data.mjs` |
| Artillerie | `siege-controller.mjs` | `siege-data.mjs` |
| Réputation | `reputation-controller.mjs` | `reputation-data.mjs` |
| Flottes | `fleet-controller.mjs`, `fleet-battle-controller.mjs` | `fleet-data.mjs` |
| Recrutement de flotte | `fleet-recruitment-controller.mjs` | `fleet-recruitment-data.mjs` |
| Vie à bord | `life-controller.mjs` | `life-data.mjs`, `life-multiplayer.mjs` |
| Divertissements | `entertainment-controller.mjs` | `entertainment-data.mjs` |
| Abordage | `boarding-controller.mjs` | `boarding-data.mjs` |
| Progression équipage | `crew-development-controller.mjs` | `crew-development-data.mjs` |
| Relations | `crew-relations-controller.mjs` | `crew-relations-data.mjs` |
| Registre | `crew-roster-controller.mjs` | `crew-roster-data.mjs` |
| Quarts/fatigue | `crew-watch-controller.mjs` | `crew-watch-data.mjs` |
| Cycle journalier | `daily-cycle-controller.mjs` | `daily-cycle-data.mjs` |
| Identité/pétardage | `ship-disguise-controller.mjs` | `ship-disguise-data.mjs` |
| Bibliothèque | `library-controller.mjs` | `library-data.mjs` |
| Assistant de navire | `ship-wizard.mjs` | `library-data.mjs`, `ship-data.mjs` |
| Outils/compendiums | `world-tools.mjs`, `reference-packs.mjs` | `campaign-reference-*.mjs` |

## Données de navire

`scripts/ship-data.mjs` est le noyau commun.

Symboles importants :

- `MODULE_ID`
- `DEFAULT_SS_SHIP_DATA`
- `getSSShipData()`, `normalizeSSShipData()`
- `deriveShipState()`
- `getNavigationBreakdown()`, `getNavigationDC()`
- `getRelativeNavalGeometry()`, `getNavalProximity()`
- `getSceneWindDirection()`, `getWindState()`

Une grande partie des contrôleurs importe ce module.

## Persistence

Le projet privilégie les **flags Foundry** sur les Actors Vehicle et les Scenes.

Exemples de constantes de flags :

- `REPUTATION_FLAG`
- `FLEET_FLAG`, `FLEET_BATTLE_FLAG`
- `LIFE_FLAG`
- `ENTERTAINMENT_FLAG`
- `BOARDING_FLAG`
- `CREW_RELATIONS_FLAG`
- `CREW_ROSTER_FLAG`
- `CREW_WATCH_FLAG`
- `DAILY_CYCLE_FLAG`
- `PIRACY_FLAG`
- `SIEGE_FLAG`
- `HAZARDS_FLAG`
- `IMPROVEMENTS_FLAG`
- `DISGUISE_FLAG`

Les modules data exposent généralement `default*`, `normalize*`, `get*` et `set*`. Cette normalisation sert de mécanisme de migration souple pour les données persistées.

Les préférences d'interface sont principalement des `game.settings` de scope `client`; les règles et paramètres de monde sont scope `world`.

## Settings

Définis dans `scripts/settings.mjs`.

### Monde

- `navigationCombatDc`
- `navigationOutsideDc`
- `infamyDcBase`
- `enableCriticalWounds`
- `autoApplyRamDamage`
- `multiplayerHistoryLimit`
- `primaryShipUuid`

### Client

Incluent notamment :

- bouton de fiche et mode d'ouverture ;
- overlays vent/naval ;
- HUD visible, densité, repli, position ;
- notifications multijoueur ;
- rotation automatique.

## Multijoueur

`scripts/multiplayer.mjs` gère les sockets et la récupération de connexion.

`scripts/multiplayer-state.mjs` gère l'audit persistant et l'annulation.

`scripts/multiplayer-history.mjs` fournit l'interface de consultation.

`scripts/life-multiplayer.mjs` adapte Vie à bord aux actions des joueurs.

Flux simplifié :

```mermaid
sequenceDiagram
    participant J as Joueur
    participant C as Client
    participant M as MJ actif
    participant A as Actor Vehicle
    J->>C: choisit / lance
    C->>M: requête socket avec identifiant
    M->>M: valide droits + phase + état
    M->>A: mutation des flags
    M->>A: ajoute audit
    M-->>C: accusé / resynchronisation
```

## HUD

`scripts/campaign-hud.mjs` affiche les ressources de campagne et les états multijoueurs. Le navire principal est mémorisé par `primaryShipUuid`. Les préférences de présentation sont locales au client.

## Navigation et Canvas

- `naval-map-tools.mjs` : translation/rotation, échelle navale, déplacement, cisaillement, overlay vent.
- `naval-visuals.mjs` : secteurs et zones atteignables.
- `ship-data.mjs` : géométrie et règles.
- `NAVAL_SQUARE_FEET` encode l'échelle navale historique de 30 ft.

Le rendu visuel peut suivre une rotation libre tandis que le cap logique reste cardinal pour certains calculs.

## API publique

L'API est assemblée dans `scripts/main.mjs`. Les macros de `macros/` sont de petits wrappers qui appellent cette API.

Exemples historiques et actuels :

```js
game.modules.get("pf1-skull-and-shackles")?.api?.openSelectedDashboard();
game.modules.get("pf1-skull-and-shackles")?.api?.openSelectedShip();
game.modules.get("pf1-skull-and-shackles")?.api?.openSelectedNavalMap();
game.modules.get("pf1-skull-and-shackles")?.api?.openQuickReference();
game.modules.get("pf1-skull-and-shackles")?.api?.installWorldTools();
```

### waterAutomation

Depuis v1.26.0, `waterAutomation` est un **Proxy de compatibilité**. Il délègue à `game.modules.get("pf1-waters")?.api?.waterAutomation` si PF1 Waters est actif.

Sans PF1 Waters, seules des informations historiques minimales basées sur `flags.world.underwater` restent disponibles. Ne pas ajouter de nouvelle logique aquatique ici.

## Dépendances

### Obligatoire

- Foundry VTT 13.
- Système PF1, minimum déclaré 11.0, vérifié 11.11 dans `module.json`.

### Recommandée

- PF1 Waters (recommandation du manifeste).

### Intégrations externes

- PF1 Automation Engine peut consommer les API Skull & Shackles et PF1 Waters.
- Levels/Wall Height/Better Roofs ne sont pas des dépendances obligatoires du module actuel.

## Build et release

`build_release.ps1` crée :

```text
dist/pf1-skull-and-shackles-v<version>.zip
```

Le ZIP contient `module.json`, `README.md`, `CHANGELOG.md`, puis `scripts/`, `templates/`, `styles/`, `macros/` et `lang/`.

Les docs développeur ne sont pas incluses dans l'archive Foundry : elles restent dans le dépôt Git.

Le workflow `publish-release.yml` valide tous les `.mjs` avec `node --check`, valide les JSON, construit le ZIP, contrôle son manifeste puis crée/met à jour la release.

## Points d'extension

Pour ajouter un sous-système :

1. créer un module data avec valeurs par défaut, normalisation et get/set ;
2. créer un contrôleur UI et son template ;
3. raccorder le contrôleur à la Passerelle si pertinent ;
4. exposer une API dans `main.mjs` si une macro/intégration doit l'appeler ;
5. ajouter une macro si nécessaire ;
6. compléter l'aide rapide générée par `world-tools.mjs` ;
7. mettre à jour documentation, tests, changelog et version selon la portée.
