# Index de la documentation

Cette documentation constitue la mémoire persistante et le guide de reprise du projet. Elle doit permettre à un nouvel agent de travailler sans accès aux anciennes conversations ChatGPT/Codex.

## Ordre de lecture recommandé

Pour une reprise de session, lire dans cet ordre :

1. [../AGENTS.md](../AGENTS.md) — règles impératives et protocole de travail.
2. [STATUS.md](STATUS.md) — état technique actuel et prochaines actions.
3. [HANDOVER.md](HANDOVER.md) — passation synthétique pour un nouvel agent.
4. Le ou les documents spécialisés nécessaires à la tâche.

## Documents

- [MEMORY.md](MEMORY.md) — connaissances durables acquises au fil du projet, préférences du propriétaire, pièges, approches rejetées et contexte non évident dans le code.
- [ARCHITECTURE.md](ARCHITECTURE.md) — architecture logicielle, fichiers, flux, persistence, API, dépendances et points d'extension.
- [DECISIONS.md](DECISIONS.md) — registre chronologique des décisions techniques et fonctionnelles de type ADR.
- [ROADMAP.md](ROADMAP.md) — objectifs, demandes explicites, suggestions et dette à traiter.
- [STATUS.md](STATUS.md) — version, branche, état des fonctionnalités, tests et reprise immédiate.
- [KNOWN_ISSUES.md](KNOWN_ISSUES.md) — problèmes connus, limitations et anomalies historiques utiles à la non-régression.
- [REQUIREMENTS.md](REQUIREMENTS.md) — exigences fonctionnelles et techniques avec identifiants de traçabilité.
- [CONVENTIONS.md](CONVENTIONS.md) — conventions de code, UI, Git, erreurs, versions et maintenabilité.
- [DEVELOPMENT.md](DEVELOPMENT.md) — installation de l'environnement, développement, build et publication.
- [TESTING.md](TESTING.md) — stratégie de validation, tests existants et scénarios manuels.
- [HANDOVER.md](HANDOVER.md) — résumé autonome pour une reprise par un nouvel agent.

## Documents racine

- [../README.md](../README.md) — présentation utilisateur/développeur et installation.
- [../CHANGELOG.md](../CHANGELOG.md) — historique de versions reconstitué depuis le dépôt.
- [../module.json](../module.json) — manifeste Foundry faisant foi pour la version et les compatibilités.
- [../.github/workflows/publish-release.yml](../.github/workflows/publish-release.yml) — validation et publication automatisées.

## Règle de fiabilité

En cas de contradiction, utiliser l'ordre de preuve suivant :

1. comportement du code actuel ;
2. historique Git et manifeste de la version courante ;
3. documentation technique actuelle ;
4. changelog/README historiques ;
5. mémoire conversationnelle documentée comme telle.

Une divergence entre code et spécification doit être signalée ; elle ne doit pas être « corrigée » silencieusement.
