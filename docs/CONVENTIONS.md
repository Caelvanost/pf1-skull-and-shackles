# Conventions de développement

## Langue

- Documentation et UI : français.
- Identifiants de code, API Foundry/PF1 et noms de fichiers : anglais lorsque c'est la convention existante.
- Ne pas traduire les clés techniques existantes.

## JavaScript

Le projet utilise des modules ES `.mjs`.

Conventions observées :

- fonctions et variables : `camelCase` ;
- constantes structurantes : `UPPER_SNAKE_CASE` ;
- classes UI : `PascalCase` ;
- exports nommés privilégiés ;
- imports relatifs explicites avec extension `.mjs`.

Aucun formatter/linter automatique n'est versionné. Respecter le style du fichier modifié.

## Architecture

Pour un nouveau sous-système persistant :

- `<feature>-data.mjs` : constantes, valeurs par défaut, normalisation, dérivations, get/set ;
- `<feature>-controller.mjs` : application et interactions ;
- `templates/<feature>-controller.hbs` : vue ;
- raccordement dans `dashboard-controller.mjs` si nécessaire ;
- API/macro uniquement si une entrée externe est utile.

Éviter de mettre de la logique métier pure dans un template.

## Données

- Toujours normaliser les données de flags lues depuis d'anciens mondes.
- Fournir des valeurs par défaut explicites.
- Préserver les champs inconnus ou historiques lorsque possible.
- Ne pas supprimer des données persistantes pour simplifier un modèle sans migration documentée.

## Règles de jeu

- Distinguer « règle PF1 officielle », « règle de campagne Skull & Shackles » et « règle maison ».
- Ne pas inventer une valeur non sourcée.
- Pour les règles maison, utiliser un vocabulaire explicite dans l'UI/documentation.
- Conserver les mécanismes PF1 normaux pour les PJ/PNJ importants quand le sous-système maison ne vise que l'arrière-plan.

## Scripts d'objets

Si le travail concerne les scripts attachés aux objets PF1 :

- **Utilisation** : contexte avec tableau `attacks` ;
- **Après Utilisation** : après résolution ;
- **Basculer** : contexte avec `state`.

Lors d'une réponse au propriétaire, fournir le script complet modifié.

## Foundry

- Éviter les modifications de prototype non nécessaires.
- Utiliser les hooks Foundry et les API documentaires existantes.
- Les réglages visuels personnels doivent être `scope: "client"`.
- Les paramètres partagés de règles/campagne doivent être `scope: "world"`.
- Contrôler les permissions avant mutation par un joueur.

## Multijoueur

- Respecter le MJ actif comme autorité pour les mutations validées.
- Toute requête doit être idempotente ou protégée contre les doubles soumissions.
- Maintenir les accusés, audits et mécanismes de resynchronisation existants.
- Ne pas masquer les erreurs réseau significatives.

## Gestion d'erreurs

- Utiliser `ui.notifications.warn/error` pour les erreurs utilisateur actionnables.
- Utiliser `console.warn/error` pour le diagnostic technique.
- Ne pas avaler silencieusement une erreur qui rend l'état persistant incohérent.
- Les fallbacks doivent être conservateurs : mieux vaut refuser une automatisation que produire un état faux.

## UI

- Maintenir l'ergonomie petits écrans déjà introduite.
- Éviter d'ajouter un panneau permanent si une entrée existante (Passerelle, contrôleur, HUD) suffit.
- Préserver les choix client de densité, position et overlays.
- Réutiliser les contrôleurs existants plutôt que créer des fenêtres parallèles redondantes.

## Internationalisation

L'i18n est partielle. Pour une petite modification, suivre la convention locale du fichier. Une migration massive des chaînes vers `lang/fr.json` nécessite une décision distincte.

## Git

Messages de commit : courts, impératifs ou conventionnels, décrivant le changement. L'historique contient les deux styles, par exemple :

- `Release v1.25.0`
- `Add water depth and footing support`
- `refactor: move generic water automation to optional PF1 Waters v1.0.0`

Interdictions :

- pas de force push ;
- pas de réécriture d'historique ;
- pas de secrets ;
- pas de suppression de branches de travail actives.

Après intégration et publication, supprimer les branches de développement devenues inutiles conformément aux instructions du projet.

## Versionnage

Le dépôt suit de fait un versionnage proche de SemVer :

- patch : correctif limité ;
- minor : fonctionnalité ou évolution notable ;
- major : non observé à ce jour au-delà de 1.x.

Le champ `module.json.version` et le nom de l'asset doivent correspondre.

## Documentation

Une modification fonctionnelle doit évaluer au minimum :

- `STATUS.md`
- `HANDOVER.md`
- `MEMORY.md`
- `DECISIONS.md`
- `KNOWN_ISSUES.md`
- `REQUIREMENTS.md`
- `TESTING.md`
- `CHANGELOG.md`

Ne pas dupliquer une longue explication dans tous les fichiers : utiliser des liens.
