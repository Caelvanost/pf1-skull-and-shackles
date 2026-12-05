# Guide de développement

## Prérequis

Référence du projet :

- Foundry VTT v13 ;
- système Pathfinder 1 v11.11 ;
- Node.js disponible pour `node --check` ;
- Python disponible pour la création du ZIP par `build_release.ps1` ;
- PowerShell pour utiliser le script de build tel quel ;
- Git.

Aucune dépendance npm n'est déclarée dans ce dépôt.

## Installation locale

Cloner le dépôt puis placer ou lier le dossier dans le répertoire de modules Foundry :

```text
<Data Foundry>/modules/pf1-skull-and-shackles/
```

Le fichier attendu doit être :

```text
<Data Foundry>/modules/pf1-skull-and-shackles/module.json
```

Activer ensuite **PF1 — Skull & Shackles** dans un monde utilisant le système PF1.

## Dépendances Foundry

### Obligatoire

Le système `pf1`.

### Recommandée

`pf1-waters` pour les automatismes aquatiques génériques depuis Skull & Shackles v1.26.0.

### Intégration

`pf1-automation-engine` peut consommer les API du module et de PF1 Waters. Vérifier sa version et son contrat actuel avant de modifier une API inter-module.

Versions observées au 2026-12-06 :

- PF1 Waters : 1.6.1 ;
- PF1 Automation Engine : 1.53.25.

Ces versions ne sont pas des contraintes figées ; revalider lors d'une future intervention.

## Organisation du code

Lire [ARCHITECTURE.md](ARCHITECTURE.md).

Point de départ recommandé :

1. `scripts/main.mjs`
2. `scripts/ship-data.mjs`
3. contrôleur/data de la fonctionnalité concernée
4. template correspondant
5. `scripts/settings.mjs` si un réglage intervient

## Débogage

Dans Foundry :

- ouvrir la console développeur ;
- filtrer sur les erreurs du module ;
- vérifier l'Actor Vehicle et ses flags ;
- vérifier le MJ actif pour les fonctions multijoueurs ;
- vérifier l'état des modules associés avant d'accuser Skull & Shackles d'un comportement aquatique.

Pour les problèmes d'état, comparer données persistées et valeur normalisée par le module data concerné.

## Vérification syntaxique

PowerShell :

```powershell
Get-ChildItem scripts -Filter '*.mjs' | ForEach-Object {
  node --check $_.FullName
  if ($LASTEXITCODE -ne 0) { throw "Syntax error: $($_.Name)" }
}

python -m json.tool module.json > $null
python -m json.tool lang/fr.json > $null
```

## Build

Depuis la racine :

```powershell
.\build_release.ps1
```

Sortie :

```text
dist/pf1-skull-and-shackles-v<version>.zip
```

Le script supprime/recrée `dist/`.

## Contenu du ZIP

Le build inclut :

- `module.json`
- `README.md`
- `CHANGELOG.md`
- `scripts/`
- `templates/`
- `styles/`
- `macros/`
- `lang/`

Les documents de développement `docs/` et `AGENTS.md` sont volontairement destinés au dépôt Git et ne sont actuellement pas inclus dans le ZIP Foundry.

## Publication

Le workflow `.github/workflows/publish-release.yml` se déclenche sur un push de `module.json` vers `main`.

Il :

1. vérifie le manifeste et les URLs ;
2. valide les JSON ;
3. exécute `node --check` sur tous les `.mjs` ;
4. construit le ZIP ;
5. vérifie le manifeste et les fichiers requis dans le ZIP ;
6. crée ou met à jour la GitHub Release.

Le champ download attendu est :

```text
https://github.com/Caelvanost/pf1-skull-and-shackles/releases/download/v<VERSION>/pf1-skull-and-shackles-v<VERSION>.zip
```

## Workflow bootstrap

`.github/workflows/bootstrap.yml` est un mécanisme historique qui restaure le dépôt depuis `.bootstrap/source.zip` lorsque `.bootstrap/READY` est poussé.

Le dossier `.bootstrap` n'existe pas actuellement sur `main`. Considérer ce workflow comme **à confirmer**, pas comme supprimable sans validation.

## Travail avec les règles PF1

Les PDF de règles utilisés dans certaines sessions ne sont pas versionnés dans ce dépôt. Un nouvel agent doit disposer légalement de ses propres sources ou consulter les références autorisées.

Instructions permanentes :

- PF1 1re édition ;
- vérifier les sources avant automatisation ;
- ne pas inventer une règle manquante ;
- documenter les règles maison.

## Sécurité

Ne jamais placer dans le dépôt :

- tokens GitHub ;
- cookies/session ChatGPT ;
- configuration d'authentification Codex ;
- fichiers `.env` contenant des secrets ;
- exports privés de conversations ;
- données personnelles inutiles.
