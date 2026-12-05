# Stratégie de validation

## État actuel

Le dépôt ne contient pas de framework de tests unitaires ou d'intégration Foundry.

### Tests automatisés réellement existants

Le workflow `.github/workflows/publish-release.yml` exécute :

1. parsing JSON de `module.json` ;
2. parsing JSON de `lang/fr.json` ;
3. `node --check` sur chaque fichier `scripts/*.mjs` ;
4. construction du ZIP ;
5. vérification de la présence de `module.json`, `scripts/main.mjs`, `styles/skull-and-shackles.css`, `lang/fr.json` ;
6. vérification de la cohérence `id/version/manifest/download` dans le ZIP.

**Preuve connue** : le workflow de release v1.26.0 s'est terminé avec conclusion `success` le 2026-11-22.

Cela ne prouve pas le comportement fonctionnel dans Foundry.

## Vérifications locales minimales

```bash
for f in scripts/*.mjs; do node --check "$f" || exit 1; done
python -m json.tool module.json >/dev/null
python -m json.tool lang/fr.json >/dev/null
```

Sur Windows/PowerShell, voir [DEVELOPMENT.md](DEVELOPMENT.md).

## Scénarios manuels de non-régression

### TST-NAV-001 — Chargement
- Activer le module dans Foundry v13 / PF1 11.11.
- Ouvrir un monde contenant un Vehicle.
- Vérifier absence d'erreur console bloquante.

### TST-NAV-002 — Passerelle
- Sélectionner un Vehicle S&S.
- Ouvrir la Passerelle.
- Vérifier les raccourcis vers les contrôleurs existants.

### TST-NAV-003 — Navigation
- Configurer pilote, cap et vent.
- Vérifier le détail du modificateur et le DD.
- Vérifier qu'un changement de réglage ne corrompt pas les flags.

### TST-MAP-001 — Échelle navale
- Tester une scène PF1 standard et une scène à échelle navale.
- Déplacer d'une case navale.
- Vérifier la distance réelle 30 ft / 9 m.

### TST-MAP-002 — Rotation libre
- Tester plusieurs rotations non cardinales.
- Vérifier secteurs et cases atteignables.
- Vérifier le `rotationOffset`.

### TST-DMG-001 — Dégâts
- Appliquer dégâts à plusieurs composants.
- Tester feu, réparation et état de naufrage.
- Vérifier conservation des dégâts lors d'un recalcul d'améliorations.

### TST-CAMP-001 — Réputation
- Modifier Butin/Infamie/Déshonneur.
- Tester une vente et une imposition.
- Vérifier le HUD du navire principal.

### TST-FLEET-001 — Flotte
- Créer/charger une flotte.
- Résoudre dégâts et réparations.
- Vérifier les limites d'escadrons.

### TST-LIFE-001 — Vie à bord
- Affecter des personnages.
- Résoudre tâche/jour/nuit/rhum.
- Clore une journée.
- Vérifier le cycle journalier associé.

### TST-MP-001 — Double soumission
- Avec un joueur et un MJ, envoyer deux fois rapidement la même action.
- Vérifier une seule mutation persistante.

### TST-MP-002 — Reconnexion
- Déconnecter/reconnecter le joueur ou changer de scène.
- Vérifier resynchronisation du HUD.

### TST-MP-003 — Annulation
- Valider une action.
- L'annuler depuis l'historique MJ.
- Vérifier restauration de l'état précédent et possibilité de refaire l'action.

### TST-BOARD-001 — Abordage
- Vérifier que les PJ/PNJ importants restent gérés en combat PF1.
- Résoudre une phase d'équipage.
- Vérifier pertes et synchro de `system.crew.value`.

### TST-BOARD-002 — Suites
- Tester triage/récupération.
- Tester reddition, survivants, enrôlement et transfert de prisonniers.

### TST-WATER-001 — Sans PF1 Waters
- Désactiver PF1 Waters.
- Vérifier que Skull & Shackles se charge et que les fonctions non aquatiques restent opérationnelles.
- Vérifier que le bridge legacy ne prétend pas fournir la géométrie complète.

### TST-WATER-002 — Avec PF1 Waters
- Activer PF1 Waters.
- Vérifier que `api.waterAutomation` délègue correctement.
- Tester au moins une Region d'eau et un état d'immersion.
- Vérifier avec la version de PF1AE réellement installée si une automatisation dépend de ces données.

## Tests insuffisamment couverts

- campagnes longues avec migrations successives de flags ;
- performances avec beaucoup de tokens/navires ;
- conflits avec modules tiers ;
- plusieurs MJ connectés ;
- cas de déconnexion pendant une mutation socket ;
- toutes les combinaisons d'améliorations/avaries.

## Critères avant publication

1. Diff relu et limité au périmètre.
2. Aucun secret ajouté.
3. `module.json` cohérent.
4. Syntaxe de tous les scripts valide.
5. JSON valide.
6. Build réussi si possible.
7. Scénarios manuels pertinents exécutés lorsqu'une fonctionnalité change.
8. Documentation et changelog mis à jour.
9. Workflow de release terminé avec succès avant d'annoncer la publication comme validée.

Ne jamais présenter un scénario non exécuté comme réussi.
