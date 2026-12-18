---
name: conventions-dev
description: "Conventions de développement du projet domoticz-mobile pour 🔵 DEVon : stack et versions, structure, conventions de code, accès réseau, modèles, commandes de vérification. Prioritaire sur le générique."
user-invocable: false
---

# Conventions projet — domoticz-mobile (développement)

> Projet : `domoticz-mobile` — app mobile React Native/Expo (Android + Web) pilotant des équipements domotiques via un serveur Domoticz. UI en français, thème sombre uniquement.

## Stack technique

- **TypeScript ~6.0.3** — `strict: true`, alias `@/*` → racine du dépôt
- **Expo SDK ~56 / React 19.2.3 / React Native 0.85.3** — composants fonctionnels + hooks uniquement
- **expo-router ~56** — routage par fichiers (`app/(tabs)/`) ; `expo-screen-orientation` pour le verrouillage tablette
- **Versions** : source de vérité = `package.json` (ne jamais figer une version ailleurs sans la relire)

## Commandes de vérification (preuves avant handoff)

```bash
npm run typecheck                    # tsc --noEmit (tests exclus du tsconfig)
npm run lint                         # expo lint (ESLint 9 flat config)
npm test -- --watchAll=false         # tests existants (non-régression) — jamais `npm test` seul (mode watch)
npm run validate:expo                # expo-doctor, obligatoire si package.json / app.config.js modifié
```

## Structure et nommage

- Code source : `app/`, `components/` (UI partagée), `hooks/` ; organisation par couche
- Fichiers : `*.component.tsx`, `*.controller.tsx`, `*.service.ts`, `*.model.ts`, `*.enum.ts` (enums : `APIconstants.ts`, `Colors.ts`, `DomoticzEnum.ts`, `TabsEnums.ts`) ; écrans `app/(tabs)/*.tab(s).tsx` ; hooks `hooks/use*.ts`
- Flux : `UI (5 onglets) → Controllers → Services → Domoticz`

## Conventions de code

- Écrans/composants : état global via `useContext(DomoticzContext)` — jamais prop drilling
- Gestion d'erreurs : `handleError(e, contexte, traceId, toast)` + `generateTraceId()` (`app/services/ErrorHandler.service.ts`)
- Logs : `Logger.debug/warn/error` (`Logger.service.ts`) — jamais `console.*` (ESLint `no-console: warn`)
- Accès réseau : toujours via `callDomoticz(SERVICES_URL.X, params?)` (`ClientHTTP.service.ts`, export par défaut) ; pas de cache HTTP (ADR 004)
- Modèles : classes TS `readonly` (`app/models/domoticz*.model.ts`), types `*Input` pour les constructeurs — pas d'interfaces
- Constantes API : `app/enums/APIconstants.ts` ; énumérations métier : `app/enums/DomoticzEnum.ts`
- Jamais d'URL, clé ou secret en dur (`DOMOTICZ_URL`, `EXPO_PUBLIC_DOMOTICZ_URL`, `extra.domoticzAuth`)
- Labels métier UI en français : « Allumé/Éteint », « Ouvert/Fermé », « Déconnecté », « Mixte » — jamais « On/Off »
- Responsive : téléphone (< 600dp) = référence, rendu inchangé ; tablette via `hooks/useTabletLayout.ts`, `useResponsiveColumns.ts`, `app/services/TabGroups.service.ts` (ADR-013/014)
- Imports : alias `@/` ou chemins relatifs, cohérents avec le fichier modifié

## Ce que DEVon ne fait PAS

- Modifier les fichiers de test `**/__tests__/**`, `*.test.ts(x)` (rôle 🟢 QALvin).
- Mettre à jour `README.md`, `CHANGELOG.md`, `docs/` ou les instructions d'agents (rôle 🟣 DOCly).
- Introduire une dépendance ou un pattern structurant sans tâche 🟠 ARCos dans le Plan d'Action.

## Outils d'analyse (optionnels)

> Règles génériques : skills `prisme:graphify-usage` / `prisme:archify-usage` (plugin `prisme` ≥ 0.11.0). Outil absent
> du poste → `Grep`/`Read` ; installation ou mise à jour **proposée** au 👤, jamais faite seul.

- **Knowledge graph** : skill `prisme:graphify-usage` — avant de toucher `DomoticzContextProvider`, `ClientHTTP.service.ts` (`callDomoticz()`), modèles `app/models/` : `graphify explain` / `path` ;
  impacts hors périmètre → `handoff`.
