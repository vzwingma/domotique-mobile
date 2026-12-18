---
name: conventions-architect
description: "Conventions architecturales du projet domoticz-mobile pour 🟠 ARCos : couches, état, accès réseau, routage, bibliothèques autorisées, intégrations externes. Prioritaire sur le générique."
user-invocable: false
---

# Conventions projet — domoticz-mobile (architecture)

> Projet : `domoticz-mobile` — app mobile React Native/Expo (Android + Web) pilotant un serveur Domoticz.

## Document d'architecture

Lire `docs/ARCHITECTURE.md`, `docs/API.md`, `docs/TESTING.md` et les ADR `docs/adr/` (001–015). Toute proposition doit rester cohérente avec l'existant ; divergence constatée → la signaler.

## Conventions architecturales

- **Couches** : UI (écrans `app/(tabs)/` + `app/components/`, `components/`) → Controllers (`app/controllers/`) → Services (`app/services/`, dont `ClientHTTP`) → Utilitaires (`DataUtils`, `Validator`, `Logger`, `ErrorHandler`). Modèles : `app/models/` ; enums : `app/enums/` ; hooks : `hooks/`.
- **État partagé** : uniquement via `DomoticzContextProvider` / `useContext(DomoticzContext)` ; pas de nouveau conteneur d'état global sans décision (ADR).
- **Accès réseau** : toujours via `callDomoticz()` (`ClientHTTP.service.ts`) ; jamais d'appel `fetch` depuis l'UI ou un controller. Pas de cache HTTP (ADR-004) ; rafraîchissement orchestré par `RefreshOrchestrator.service.ts` (ADR-005).
- **Routage** : expo-router par fichiers ; onglets déclarés dans `app/(tabs)/_layout.tsx` (Favoris, Lumières, Volets, Températures, Maison).
- **Responsive** : téléphone = référence inchangée ; tablette (≥ 600dp) paysage, onglets fusionnés (ADR-013/014).
- **Bibliothèques** : celles de `package.json` ; toute nouvelle dépendance structurante ou native = ADR (impact rebuild APK/dev-client, `docs/DEPLOIEMENT.md`) et gate `validate:expo`.

## Décisions d'architecture (ADR)

- Fichier `docs/adr/NNN-titre-court.md` pour chaque décision majeure : nouvelle dépendance structurante, changement de pattern, décision de sécurité/CI/déploiement.
- ARCos prépare le contenu ; 🟣 DOCly rédige le fichier (skill `adr-writing`) ; modèle : `docs/adr/ADR-TEMPLATE.md`.

## Intégrations externes

- **Serveur Domoticz** : API JSON `json.htm?type=command&param=…` (`app/enums/APIconstants.ts`, `docs/API.md`), Basic Auth.
- Configuration URL/auth : variables `DOMOTICZ_URL` / `EXPO_PUBLIC_DOMOTICZ_URL`, `DOMOTICZ_AUTH` ou `extra.domoticzAuth` (`app.config.js`, fichiers `.env*` — jamais lus ni commités).
- **CI/qualité** : GitHub Actions + SonarCloud (`vzwingma_domotique-mobile`) ; **build/déploiement** : EAS (ADR-010/011).

## Handoff vers ⚫ MAINa

ARCos ne crée ni tâches ni plan. Il livre : analyse comparative (≥ 2 options) + recommandation, puis découpage **candidat** (tâches logiques + dépendances + effort) comme entrée du Plan d'Action.

## Outils d'analyse (optionnels)

> Règles génériques : skills `prisme:graphify-usage` / `prisme:archify-usage` (plugin `prisme` ≥ 0.11.0). Outil absent
> du poste → `Grep`/`Read` ; installation ou mise à jour **proposée** au 👤, jamais faite seul.

- **Knowledge graph** : skill `prisme:graphify-usage` — `graphify-out/GRAPH_REPORT.md` (god nodes, communautés, ponts)
  pour couplage et rayon d'impact de chaque option ; points sensibles : `DomoticzContextProvider`, `ClientHTTP.service.ts` (`callDomoticz()`), modèles `app/models/`.
- **Architecture** : skill `prisme:archify-usage` — Archify **non installé** à date. Proposer son installation au 👤
  quand une analyse aurait servi (choix d'architecture, refonte, revue de gate) ; langage visé : `ts`.
