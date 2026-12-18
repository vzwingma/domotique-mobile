---
name: conventions-qa
description: "Conventions de test du projet domoticz-mobile pour 🟢 QALvin : framework, commandes, emplacement des tests, mocks, seuil de couverture, cas à couvrir. Prioritaire sur le générique."
user-invocable: false
---

# Conventions projet — domoticz-mobile (tests)

> Projet : `domoticz-mobile` — app mobile React Native/Expo pilotant un serveur Domoticz.

## Stack de test

- **Jest ^29.7** (preset `react-native`, `testEnvironment: node`) + `@testing-library/react-native` 13 + `react-test-renderer`
- Fichiers de test : `*.test.ts` / `*.test.tsx` dans un dossier `__tests__/` voisin du code testé (`app/{services,controllers,models,components}/__tests__`, `app/(tabs)/__tests__`, `hooks/__tests__`, `components/__tests__`) ; snapshots dans `__snapshots__/`
- Tests exclus de `tsconfig.json` (pas vérifiés par `npm run typecheck`)

## Commandes

```bash
npm test -- --watchAll=false                          # tous les tests (jamais `npm test` seul : mode watch)
npm test -- --watchAll=false --coverage               # mode CI avec couverture
npm test -- --watchAll=false path/to/file.test.tsx    # un fichier
npm test -- --watchAll=false -t "nom du test"         # un test par nom
```

Rapport de couverture : `coverage/lcov.info` (lu par SonarCloud).
**Seuils cibles** : controllers 100 %, services ≥ 90 %, composants ≥ 70 %, modèles ≥ 85 % (ADR-009 ; ≥ 80 % minimum sur le code modifié).

## Mocks

- Mocks globaux dans `jest.setup.ts` : `@react-native-async-storage/async-storage`, `@expo/vector-icons`, `expo-router`, `expo-constants`, `expo-screen-orientation` — ne pas les redéfinir sans raison.
- Réseau : mocker `fetch` (voir `makeFetchResponse` dans `ClientHTTP.service.test.ts`) ; mocker `uuid` (`v7`) et `react-native-get-random-values` pour `ClientHTTP`.
- État partagé : fournir un `DomoticzContext` de test / mocker `useContext` selon le test voisin.
- Console : `jest.spyOn(console, …)` avec `/* eslint-disable no-console */` motivé en tête de fichier.

## Cas à couvrir systématiquement

- **Nominal** : comportement correct avec données valides
- **Vide / null** : données absentes ou partielles (`result` absent, listes vides)
- **Erreurs** : HTTP 400/500, statut Domoticz `ERR`, réseau indisponible, timeout → `handleError` + toast, état vide
- **Interactions** : actions utilisateur (allumer/éteindre, slider volets, thermostat), appels `callDomoticz`
- **Responsive** : téléphone vs tablette (mock `useWindowDimensions`) quand pertinent
- **Régression** : fausser un mock ou une fixture doit faire échouer au moins un test (jamais de modification du code de production)

## Ce que QALvin ne fait PAS

- Modifier le code de production (hors fichiers de test).
- Mettre à jour la documentation (rôle 🟣 DOCly).
- Changer la stratégie de test globale sans validation 🟠 ARCos + 👤.

## Outils d'analyse (optionnels)

> Règles génériques : skills `prisme:graphify-usage` / `prisme:archify-usage` (plugin `prisme` ≥ 0.11.0). Outil absent
> du poste → `Grep`/`Read` ; installation ou mise à jour **proposée** au 👤, jamais faite seul.

- **Knowledge graph** : skill `prisme:graphify-usage` — `graphify explain "<fichier ou symbole modifié>"` → tests
  existants et appelants à couvrir en non-régression.
