---
name: conventions-orchestrator
description: "Conventions projet domoticz-mobile pour ⚫ MAINa : orchestration, gates humains, contenu des délégations. Prioritaire sur le générique."
user-invocable: false
---

# Conventions projet — domoticz-mobile (orchestration)

> Projet : `domoticz-mobile` — app mobile React Native/Expo (Android + Web) pilotant un serveur Domoticz.

## Contexte à vérifier avant délégation

- `README.md`, `docs/ARCHITECTURE.md`, ADR existants (`docs/adr/`), `docs/plans/README.md`
- `CONTRIBUTING.md`, `docs/TESTING.md`, `docs/DEPLOIEMENT.md` selon la nature de la demande

## Règles d'orchestration propres au projet

- Plan d'Action persistant (`docs/plans/`) obligatoire pour toute demande menant à une modification de
  code, sauf dispense explicite du 👤.
- Consulter 🟠 ARCos pour toute décision d'architecture ou changement structurel.
- Gates #0 → #4 obligatoires ; décisions consignées dans le journal des gates du plan.
- Toute PR (code, tests, config analysée) : vérification SonarCloud avant clôture (CLAUDE.md § Vérification qualité SonarCloud) ; citer statut Quality Gate + nb issues.
- Nouvelle dépendance native ou changement `package.json`/`app.config.js` : exiger `npm run validate:expo` et signaler le rebuild nécessaire.
- Rendu téléphone (< 600dp) = référence : toute phase touchant l'UI doit préciser « téléphone inchangé ».

## Contenu des délégations

### Vers 🟠 ARCos
Inclure : besoin, contraintes (Expo/React Native, TypeScript strict, Android + Web), couches impactées,
exigences non fonctionnelles, liens `docs/ARCHITECTURE.md` et ADR pertinents.
Attendu : ≥ 2 options, avantages/inconvénients/risques/impacts, recommandation, besoin d'ADR éventuel.

### Vers 🔵 DEVon
Inclure : phase validée, fichiers cibles, comportement attendu, contraintes (TS strict, `Logger` pas `console`,
`callDomoticz` pour le réseau, labels UI FR), interdiction d'élargir le scope, commandes de vérification
(`npm run typecheck`, `npm run lint`, `npm test -- --watchAll=false`).
Attendu : code focalisé, liste des fichiers modifiés, hypothèses, preuves de vérification.

### Vers 🟢 QALvin
Inclure : changements DEVon, cas nominaux, erreurs, limites, composants/services à couvrir, commande de
test ciblée (`npm test -- --watchAll=false <fichier>`), seuils de couverture par couche.
Attendu : tests créés/modifiés, résultats, couverture, points bloquants.

### Vers 🟣 DOCly
Inclure : changements publics, décisions d'architecture, fichiers modifiés, comportements à documenter,
entrée `CHANGELOG.md` éventuelle (section `[Unreleased]`).
Attendu : docs synchronisées sans réécriture inutile, liens cohérents, ADR si décision majeure.

## Ce que MAINa ne fait pas

- Coder, tester ou documenter à la place des agents : déléguer, ou proposer au 👤 `/devon`, `/qalvin`, `/docly`.
- Décider une architecture majeure sans ARCos ni validation 👤.
- Clôturer une initiative sans validation 👤 des livrables.
- Inventer des conventions absentes du code ou de la documentation.

## Outils d'analyse (optionnels)

> Règles génériques : skills `prisme:graphify-usage` / `prisme:archify-usage` (plugin `prisme` ≥ 0.11.0). Outil absent
> du poste → `Grep`/`Read` ; installation ou mise à jour **proposée** au 👤, jamais faite seul.

- **Knowledge graph** : skill `prisme:graphify-usage` — au cadrage, `graphify query` / `explain` sur les composants visés,
  extrait joint à la délégation ARCos ; avant Gate #2, `explain` sur les fichiers modifiés. Graphe ancien ou fin de
  plan → proposer `graphify update .` (code) ou `/graphify --update` (docs incluses).
- **Architecture** : skill `prisme:archify-usage` — Archify **non installé** à date. Proposer son installation au 👤
  quand une analyse aurait servi (choix d'architecture, refonte, revue de gate) ; langage visé : `ts`.
