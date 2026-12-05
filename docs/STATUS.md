# État actuel du projet

**Date de mise à jour : 2026-12-06**

## Référence Git

- Dépôt : `Caelvanost/pf1-skull-and-shackles`
- Branche stable distante auditée : `main`
- Commit stable audité avant restructuration : `fca09414ce808fd4d52a620fe8d3b83e1bc60097`
- Version stable avant restructuration : **1.26.0**
- Version actuelle : **1.26.1**
- Commit d'intégration documentaire : `2678855514247fd5c357e351bff493002e607200`
- Release v1.26.1 : publiée avec l'asset `pf1-skull-and-shackles-v1.26.1.zip`
- Branche de restructuration `docs/persistent-project-memory` : fusionnée ; suppression distante restant à effectuer car l'outil GitHub utilisé lors de cette session n'expose pas la suppression de branche.

Aucune modification locale non poussée n'était observable depuis l'environnement de l'agent. Le dépôt distant ne permet pas de conclure qu'aucun développeur n'en possède sur sa machine.

## Dernière évolution fonctionnelle

La v1.26.0 a extrait toute la logique générique des corps d'eau vers **PF1 Waters**.

Skull & Shackles conserve :

- toutes les mécaniques navales/campagne ;
- un pont API `waterAutomation` pour les anciens consommateurs ;
- aucun moteur géométrique aquatique propre.

## Fonctionnalités opérationnelles d'après le code et l'historique

- Vehicle PF1 enrichis par données S&S.
- Passerelle et contrôleur naval.
- Carte navale, vent, déplacement, secteurs, cisaillement.
- Dégâts par composants, incendie, naufrage, réparations.
- Dangers, météo, récifs et Régate.
- Améliorations de navire.
- Voyages, poursuites, rencontres en mer.
- Piraterie, prises, cargaison, prisonniers et rançons.
- Engins de siège/artillerie.
- Butin, Infamie, Déshonneur et impositions.
- Flottes et affrontements.
- Recrutement de flotte.
- Vie à bord.
- Divertissements pirates multijoueurs.
- Abordage et sous-système maison d'équipage.
- Après-abordage, triage, récupération, reddition, survivants.
- Progression/cohésion et mutinerie maison.
- Relations d'équipage.
- Registre consolidé.
- Quarts/fatigue maison.
- Cycle journalier.
- Identité/pétardage.
- Bibliothèque, profils et compendiums de campagne.
- HUD de campagne et historique multijoueur.

## Fonctionnalités à vérifier

Ces fonctions sont présentes mais aucune preuve de test manuel récent n'a été trouvée pendant l'audit :

- scénarios multijoueurs complets avec plusieurs clients ;
- migration d'anciens mondes à travers toutes les versions ;
- pont `waterAutomation` avec les versions actuelles de PF1 Waters/PF1AE ;
- comportement de tous les overlays sur toutes les configurations de grille ;
- interactions entre plusieurs sous-systèmes d'équipage après longues campagnes.

## Tests connus

- La release **v1.26.0** a été publiée par le workflow GitHub avec conclusion **success** le 2026-11-22.
- La release documentaire **v1.26.1** a également terminé le workflow `Publish Foundry Module Release` avec conclusion **success** le 2026-12-06 ; l'asset `pf1-skull-and-shackles-v1.26.1.zip` a été publié.
- Ce workflow exécute `node --check` sur tous les scripts, valide les JSON, construit et vérifie le ZIP.
- Aucun framework de tests unitaires/automatisés comportementaux n'est présent dans le dépôt.

## Blocages actuels

Aucun blocage fonctionnel GitHub ouvert n'a été observé lors de l'audit ; le dépôt affichait 0 issue ouverte.

## Dette technique/documentaire

- documentation historique concentrée dans un README volumineux ;
- absence antérieure de `AGENTS.md` et de `docs/` ;
- absence de `.gitignore` ;
- double entrée `1.22.0` dans le changelog ;
- workflow `bootstrap.yml` probablement historique mais non confirmé obsolète ;
- pas de tests comportementaux automatisés ;
- plusieurs contrôleurs volumineux ;
- nombreuses chaînes UI françaises codées directement dans les scripts.

## Prochaines actions recommandées

1. Supprimer la branche distante `docs/persistent-project-memory` dès qu'un outil Git autorisant la suppression est disponible.

2. Vérifier manuellement le pont avec PF1 Waters 1.6.1 et PF1 Automation Engine actuel avant toute évolution aquatique.
3. Conserver ce fichier à jour à chaque session.
