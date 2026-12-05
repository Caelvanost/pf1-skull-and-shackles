# Mémoire persistante du projet

## But

Ce fichier conserve les connaissances utiles qui ne sont pas forcément déductibles du code et qui doivent survivre à un changement de compte, de machine ou d'assistant.

### Provenance

Les informations sont annotées lorsque leur source est importante :

- **[Code]** : vérifié dans la branche `main`.
- **[Git]** : vérifié dans l'historique ou les releases.
- **[Conversation]** : exigence ou préférence explicitement formulée par le propriétaire dans les échanges de développement.
- **[Projet]** : instruction permanente du projet ChatGPT.
- **[À vérifier]** : connaissance plausible mais non démontrée dans le dépôt actuel.

Aucune mémoire locale Codex n'était exposée à l'agent lors de la restructuration du 2026-12-06. Les modifications locales non poussées d'un poste de travail n'étaient pas visibles non plus.

## Contexte historique

- **[Git]** Le dépôt public `Caelvanost/pf1-skull-and-shackles` a été créé le 2026-11-03.
- **[Git]** La v1.0.0 regroupait déjà navigation, combat naval, artillerie, réputation, flottes, vie à bord, divertissements, bibliothèque et assistant de navire.
- **[Git]** Les versions 1.1 à 1.22 ont progressivement ajouté passerelle, carte navale, aides visuelles, dangers, voyages, améliorations, piraterie, HUD/multijoueur, recrutement de flotte, compendiums de campagne, abordages, récupération, équipage, relations, registre, quarts, cycle journalier et rotation libre.
- **[Git]** Les versions 1.23 à 1.25 ont introduit dans Skull & Shackles la gestion des Regions d'eau, les trajectoires immergées, l'état PF1 « Nager », la profondeur et l'appui sur le fond.
- **[Git]** La v1.26.0 a ensuite extrait toute la logique générique des corps d'eau vers le module autonome facultatif **PF1 Waters**, en conservant uniquement un pont de compatibilité `waterAutomation`.

## Référentiel de règles

- **[Projet]** Toujours se baser sur **Pathfinder 1re édition**.
- **[Projet]** Cible : **Foundry VTT v13** avec **PF1 v11.11**.
- **[Projet]** Les règles du projet peuvent être vérifiées dans les PDF Pathfinder disponibles dans l'environnement du projet ou sur `pathfinder-fr.org` lorsque nécessaire.
- **[Conversation/Projet]** Ne pas inventer une valeur ou règle absente des sources. Le code suit déjà ce principe dans plusieurs tables, par exemple les profils de voyage.
- **[Code/README]** Certaines mécaniques sont explicitement maison : combat abstrait d'équipage, progression/cohésion, fatigue d'équipage, récupération abstraite. Elles ne doivent pas être présentées comme des règles officielles PF1.

## Préférences et exigences du propriétaire

- **[Projet]** Quand un script d'objet est modifié dans une réponse, fournir le **script complet**, pas seulement les lignes changées.
- **[Projet]** Les scripts d'objet disposent des contextes :
  - Utilisation : `attacks` disponible ;
  - Après Utilisation ;
  - Basculer : `state` disponible.
- **[Conversation]** Le propriétaire préfère une répartition claire des responsabilités entre modules, plutôt que des automatismes concurrents.
- **[Conversation]** Le type de mouvement aquatique ne doit pas être modifié par Skull & Shackles ; cette responsabilité a d'abord été déléguée à PF1 Automation Engine puis la logique générique d'eau a été extraite dans PF1 Waters.
- **[Conversation/Git]** Le statut PF1 natif **« Nager »** doit refléter l'état de nage réel ; il doit disparaître lorsque le token quitte l'eau ou lorsqu'il a pied. Cette logique appartient maintenant à PF1 Waters, pas à Skull & Shackles.
- **[Conversation/Git]** Une étendue d'eau peut avoir une profondeur ; le fond est `surface - profondeur`. Un token ne descend pas sous le fond et peut être immergé tout en ayant pied.
- **[Projet]** Pour toute mise à jour publiée d'un module, maintenir `module.json`, le lien de téléchargement de release et la release GitHub cohérents ; supprimer les branches de développement inutiles après intégration.
- **[Conversation]** La documentation doit être une mémoire de projet réelle, pas un résumé superficiel.

## Frontières entre modules

### Skull & Shackles

Responsable des mécaniques spécifiques de la campagne et du jeu naval : navires, combat naval, équipage, campagne, HUD, multijoueur et outils Skull & Shackles.

### PF1 Waters

- **[Git]** Depuis Skull & Shackles v1.26.0, propriétaire de la logique générique des Regions d'eau.
- **[Git, vérifié 2026-12-06]** version observée : **1.6.1**, Foundry 13, PF1 minimum 11.0 / vérifié 11.11.
- Skull & Shackles recommande le module mais doit continuer à fonctionner sans lui pour toutes les fonctionnalités non aquatiques.
- Les nouvelles intégrations doivent utiliser directement l'API de `pf1-waters`.
- Le pont `game.modules.get("pf1-skull-and-shackles")?.api?.waterAutomation` existe pour la compatibilité historique.

### PF1 Automation Engine

- **[Git, vérifié 2026-12-06]** version observée : **1.53.25**, Foundry 13.351, PF1 11.11.
- Recommande Skull & Shackles et PF1 Waters.
- Les interactions exactes doivent être vérifiées dans son dépôt avant de modifier une API partagée.

## Multijoueur : enseignements validés

- **[Code/README]** Les joueurs initient leurs actions depuis le HUD, mais les mutations sensibles sont arbitrées par le MJ actif.
- **[Code/README]** Les requêtes utilisent des identifiants uniques et des verrous pour éviter les doubles soumissions.
- **[Code]** Un historique persistant permet audit et annulation/correction de la dernière action active d'un sous-système.
- **[Code]** La reconnexion, les changements de scène et le retour réseau déclenchent des resynchronisations.
- Conserver cette architecture autoritative : ne pas faire muter directement l'état mondial par un client joueur si le sous-système utilise déjà la validation MJ.

## Navigation et géométrie

- **[Code/Git]** Une case navale S&S vaut **9 m / 30 ft** ; le code convertit l'échelle de la scène.
- **[Git]** Depuis v1.22, les overlays et déplacements visuels suivent la rotation réelle du token avec `rotationOffset`.
- **[Git]** Le cap logique cardinal reste conservé pour certaines règles existantes comme le vent.
- **[Git]** L'encombrement mécanique Foundry d'un token navire reste volontairement approximatif quand il est tourné.

## Approches rejetées ou remplacées

1. **Skull & Shackles propriétaire de l'eau générique** — remplacé en v1.26.0 par PF1 Waters afin d'éviter la duplication et rendre la mécanique réutilisable.
2. **Skull & Shackles modifie `movementAction` pour imposer `swim`** — abandonné en v1.24.2 ; responsabilité déléguée.
3. **Icône/effet de nage personnalisé** — supprimé en v1.24.1 au profit du statut natif PF1.
4. **Overlay de secteurs navals basé uniquement sur cap cardinal** — corrigé en v1.22 pour suivre la rotation visuelle réelle.
5. **Résoudre l'abordage entièrement avec le sous-système d'équipage** — non souhaité : les PJ et PNJ importants continuent le combat PF1 normal ; le sous-système maison ne représente que la mêlée de fond.
6. **Faire avancer automatiquement un calendrier externe lors du cycle journalier** — explicitement non fait.

## Pièges à éviter

- Ne pas réintroduire `scripts/water-regions.mjs` dans Skull & Shackles sans décision explicite : ce serait une régression d'architecture.
- Ne pas traiter une règle maison comme une règle PF1 officielle.
- Ne pas confondre rotation visuelle libre et cap logique utilisé par certaines règles.
- Ne pas créer de doublons d'Actors/PNJ lorsque les registres agrègent déjà les sous-systèmes.
- Ne pas considérer une release GitHub comme validée tant que le workflow n'a pas terminé avec succès.
- Ne pas supposer que le dépôt distant reflète des modifications locales non poussées.
- Le workflow `bootstrap.yml` est un vestige de restauration initiale ; il est inactif tant que `.bootstrap/READY` n'existe pas. Ne pas le supprimer sans décision.
