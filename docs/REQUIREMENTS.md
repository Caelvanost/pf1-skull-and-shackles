# Exigences fonctionnelles et techniques

## Convention

- **F** : exigence fonctionnelle.
- **T** : exigence technique.
- **U** : exigence d'interface/utilisabilité.
- **P** : exigence de processus.
- **S** : exigence de source/règles.

Les exigences décrivent le comportement attendu. Le code actuel reste la preuve du comportement effectivement implémenté.

## Socle

### T-001 — Foundry VTT
Le module doit fonctionner sous **Foundry VTT v13**.

**Acceptation** : le manifeste déclare Foundry 13 et le module se charge sans erreur syntaxique dans cette génération.

### T-002 — Système PF1
Le module doit fonctionner avec **Pathfinder 1**, cible de développement **PF1 v11.11**.

**Acceptation** : le manifeste et les tests manuels de référence utilisent PF1 11.11.

### T-003 — Vehicle natif PF1
Les navires doivent rester basés sur les Actors PF1 `Vehicle`, enrichis par les données S&S.

**Refusé** : introduire un type de document propriétaire uniquement pour réorganiser le code.

### T-004 — Données persistantes non destructives
Les migrations/normalisations doivent préserver les données de monde existantes autant que possible.

**Acceptation** : les normaliseurs ajoutent des valeurs manquantes sans effacer arbitrairement les données historiques.

## Sources et fidélité aux règles

### S-001 — Pathfinder 1re édition
Les règles doivent être basées sur PF1 1re édition.

### S-002 — Priorité aux sources
Lorsqu'une valeur de règle n'est pas présente dans les sources, elle ne doit pas être inventée.

### S-003 — Règles maison identifiées
Toute règle maison doit être clairement distinguée des règles officielles.

**Exemples actuels** : combat abstrait d'équipage, progression/cohésion, fatigue d'équipage et certaines récupérations.

## Navire et navigation

### F-001 — Profil naval
Un Vehicle S&S doit pouvoir stocker et dériver ses données navales complémentaires.

### F-002 — Navigation
Le module doit calculer les DD et modificateurs de navigation selon l'état du navire, du pilote, du vent, des améliorations et des avaries applicables.

### F-003 — Échelle navale
La carte navale doit représenter une case S&S de **30 ft / 9 m**, indépendamment de la taille d'une case Foundry standard.

### F-004 — Cap et rotation
Le module doit permettre une rotation visuelle libre du token tout en conservant les données logiques nécessaires aux règles existantes.

### F-005 — Vent
Le module doit suivre et afficher la direction du vent sur les scènes navales lorsque le réglage client l'autorise.

### F-006 — Dégâts de navire
Les dégâts et réparations doivent pouvoir cibler les composants du navire et gérer les états associés : feu, naufrage, ralentissement, etc.

## Carte navale

### F-010 — Déplacement
Le contrôleur de carte navale doit appliquer les déplacements accordés sans lancer à la place du contrôleur les tests de navigation qui précèdent ces déplacements.

### F-011 — Secteurs
Les secteurs proue/poupe/bâbord/tribord et les aides visuelles doivent suivre l'orientation réelle du token.

### F-012 — Cisaillement
Le planificateur de cisaillement doit suivre le départ, le flanc et la longueur nécessaire avant de déclarer le trajet valide.

## Campagne

### F-020 — Réputation
Le module doit suivre Butin, Infamie, Déshonneur, ports, ventes et impositions selon les règles intégrées.

### F-021 — Flottes
Le module doit gérer composition, officiers, avantages, affrontements et dégâts de flottes.

### F-022 — Recrutement de flotte
Le module doit assister le recrutement mercenaire et les alliés de campagne sans inventer des profils non sourcés.

### F-023 — Piraterie et prises
Le module doit gérer les proies, cargaisons, équipages de prise, ventes, prisonniers et rançons prévus par le sous-système.

### F-024 — Voyages
Le module doit assister déplacements longue distance, poursuites et rencontres en mer.

### F-025 — Dangers/Régate
Le module doit gérer les dangers et scénarios de course implémentés dans `hazards-*.mjs`.

### F-026 — Améliorations de navire
Le module doit gérer les améliorations, leurs coûts/DD, constructeurs et effets sans perdre les dégâts existants lors des recalculs.

## Vie à bord et équipage

### F-030 — Vie à bord
Le module doit suivre tâches, actions de jour/nuit, rhum et progression journalière des personnages.

### F-031 — Divertissements
Les jeux de pirates implémentés doivent permettre participation et jets des joueurs lorsque le mode multijoueur le prévoit.

### F-032 — Abordage hybride
Les PJ/PNJ importants combattent avec PF1 normal ; le combat abstrait d'équipage ne représente que la mêlée de fond.

### F-033 — Suites d'abordage
Le module doit pouvoir suivre pertes, triage, récupération, reddition, survivants, enrôlement et prisonniers sans supprimer les données individuelles existantes.

### F-034 — Relations
Les attitudes et camps probables doivent rester persistants et modifiables par le MJ.

### F-035 — Registre
Le registre doit agréger les personnages déjà suivis dans plusieurs sous-systèmes sans créer de doublons destructifs.

### F-036 — Quarts et fatigue
La fatigue d'équipage est une règle maison ; elle ne doit pas injecter silencieusement des conditions PF1 officielles.

### F-037 — Cycle journalier
Le cycle doit coordonner les sous-systèmes sans avancer automatiquement un calendrier externe.

## Multijoueur et permissions

### F-040 — Actions joueur
Un joueur propriétaire d'un personnage peut initier les actions explicitement prévues depuis son client.

### T-040 — Autorité MJ
Les mutations persistantes multijoueurs sensibles doivent être validées par le MJ actif.

### T-041 — Anti-double soumission
Les requêtes doivent utiliser identifiants/verrous/contrôles suffisants pour éviter les doubles résolutions.

### T-042 — Audit
Les actions multijoueurs validées doivent être auditables et les dernières actions actives doivent pouvoir être annulées/corrigées lorsque le sous-système le supporte.

### T-043 — Reconnexion
Les clients doivent pouvoir se resynchroniser après changement de scène, reconnexion ou retour réseau.

## HUD et UI

### U-001 — HUD de campagne
Le HUD doit afficher au minimum les ressources principales du navire lié et fournir les états d'action multijoueur pertinents.

### U-002 — Préférences client
Densité, repli, position et overlays doivent rester des préférences client lorsque leur portée est purement visuelle.

### U-003 — Petits écrans
Le HUD doit conserver un mode utilisable sur petits écrans.

### U-004 — Français
L'interface est actuellement francophone. Les identifiants techniques restent en anglais lorsqu'ils correspondent à l'API/code.

## Eau et modules associés

### T-050 — Eau déléguée à PF1 Waters
Skull & Shackles ne doit plus implémenter son propre moteur générique de Regions aquatiques.

### T-051 — Compatibilité legacy
Le pont `waterAutomation` de Skull & Shackles peut rester pour compatibilité historique, mais les nouvelles intégrations doivent viser PF1 Waters.

### T-052 — movementAction
Skull & Shackles ne doit pas modifier `TokenDocument.movementAction` pour imposer la nage.

## Publication et maintenance

### P-001 — Changelog
Toute modification significative publiée doit être documentée dans `CHANGELOG.md`.

### P-002 — Release
Une version publiée doit avoir un `module.json` cohérent et une release GitHub avec l'asset attendu.

### P-003 — Documentation persistante
Toute décision durable ou connaissance non évidente doit être consignée dans `docs/`.

### P-004 — Pas de secrets
Aucun secret, token ou fichier d'authentification ne doit entrer dans Git.

### P-005 — Préserver le travail local
Avant une opération destructive, vérifier les modifications locales ; un audit distant ne suffit pas.
