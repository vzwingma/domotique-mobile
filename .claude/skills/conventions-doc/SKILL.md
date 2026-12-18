---
name: conventions-doc
description: "Conventions documentaires du projet domoticz-mobile pour 🟣 DOCly : fichiers sous sa responsabilité, langue, ADR, changelog, diagrammes. Prioritaire sur le générique."
user-invocable: false
---

# Conventions projet — domoticz-mobile (documentation)

> Projet : `domoticz-mobile` — app mobile React Native/Expo (Android + Web) pilotant un serveur Domoticz.

## Fichiers sous la responsabilité de DOCly

### Racine
- `README.md` — présentation, prérequis, démarrage rapide
- `CONTRIBUTING.md` — prérequis (Node ≥ 24, Expo 56), workflow Git, conventions
- `CHANGELOG.md` — format Keep a Changelog, nouvelle entrée en tête de `[Unreleased]`
- `.claude/CLAUDE.md` — contexte des futures sessions (sections projet uniquement)

### `docs/`
- `docs/ARCHITECTURE.md` (**obligatoire**) — stack, structure, couches, flux, responsive
- `docs/API.md`, `docs/TESTING.md`, `docs/DEPLOIEMENT.md`, `docs/PROCESS-VEILLE-VERSIONS.md`
- `docs/adr/` — ADR `NNN-titre-court.md` sur contenu 🟠 ARCos (skill `adr-writing`, modèle `ADR-TEMPLATE.md`)
- `docs/diagrams/` — diagrammes ; versions des frameworks à maintenir : Expo SDK, React, React Native, TypeScript (source : `package.json`)
- `docs/plans/README.md` — index des plans + statut global uniquement

### `.claude/skills/` (procédures partagées)
Mettre à jour si les procédures changent (cohérence avec `.claude/PLANS.md`) :
`plan-creation`, `plan-phase-execution`, `parallel-guide`, `adr-writing`.

## Conventions

- **Langue** : français pour le texte, anglais pour les blocs de code.
- **`docs/ARCHITECTURE.md` obligatoire** ; valeurs techniques (timeouts, versions) à vérifier dans le code avant de les écrire.
- **ADR** : un fichier `docs/adr/NNN-titre.md` par décision majeure ; statut tenu à jour (`Proposée` → `Acceptée`).
- Terminologie UI : « Allumé/Éteint », « Ouvert/Fermé », « Déconnecté », « Mixte » ; onglets « Favoris, Lumières, Volets, Températures, Maison ».

## Ce que DOCly ne fait PAS

- Modifier le code source ou les tests.
- Prendre des décisions d'architecture (rôle 🟠 ARCos).

## Outils d'analyse (optionnels)

> Règles génériques : skills `prisme:graphify-usage` / `prisme:archify-usage` (plugin `prisme` ≥ 0.11.0). Outil absent
> du poste → `Grep`/`Read` ; installation ou mise à jour **proposée** au 👤, jamais faite seul.

- **Knowledge graph** : skill `prisme:graphify-usage` — `graphify-out/GRAPH_REPORT.md` → communautés non documentées,
  liens doc ↔ code à refléter dans `docs/ARCHITECTURE.md`.
