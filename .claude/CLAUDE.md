# Instructions Claude — domoticz-mobile

## 🗿 Mode communication

Mode caveman **full** actif par défaut pour toute session. Règles :
- Supprimer : articles, remplissage (just/really/basically/actually/simplement), formules de politesse, hedging
- Fragments OK. Synonymes courts. Termes techniques exacts. Blocs de code inchangés.
- Désactiver uniquement sur demande explicite : `stop caveman` ou `normal mode`

---

## Règle obligatoire MAINa — Plan + ADR

Toute initiative architecturale ou infrastructure (nouvelle fonctionnalité, migration, changement de composant) doit produire **avant** de marquer la tâche terminée :
1. Un fichier `Plan d'Action` dans `docs/plans/NNN_nom.plan.md` (incrémenter le numéro)
2. Un ADR dans `docs/adr/NNN-titre-court.md` si décision architecturale majeure (`Proposée` avant Gate #1, `Acceptée` au `GO`)
3. Une mise à jour de l'index `docs/plans/README.md`

Ces livrables sont créés dans le même lot que l'implémentation, pas après coup.

---

## 👋 Agents

Projet **domoticz-mobile** : architecture multi-agents orchestrée par le **👤 Développeur humain**, via des
**Plans d'Action (AP)** et des gates humains stricts.

| Agent | Rôle | Livrable |
|---|---|---|
| ⚫ **MAINa** | Maître orchestrateur : cadre, consulte ARCos, crée le Plan d'Action, délègue, tient les gates | Plan d'Action validé + orchestration traçable |
| 🟠 **ARCos** | Architecte en lecture seule, consulté par MAINa | ≥ 2 options comparées + recommandation, contenu ADR |
| 🔵 **DEVon** | Implémentation dans le périmètre du plan | Code + preuves (build, lint, tests existants) |
| 🟢 **QALvin** | Tests nominal / erreurs / limites | Tests verts, couverture, détection de régression |
| 🟣 **DOCly** | Documentation | README, `docs/`, ADR à jour |

Détails : agents du plugin `prisme`. Les sous-agents ne s'adressent pas au 👤 : questions +
bloc `handoff` rendus à MAINa, qui les pose au gate.

---

## 🔄 Workflow strict

1. **Cadrage** (👤) → besoin + critères d'acceptation
2. **Analyse solutions** (🟠 ARCos) → ≥ 2 options + recommandation → **Gate #0** (choix solution)
3. **Plan d'Action** (⚫ MAINa) + ADR `Proposée` → **Gate #1** (validation plan)
4. **Implémentation** (🔵 DEVon) → revue auto code + sécurité → **Gate #2** (validation code)
5. **Tests** (🟢 QALvin) → **Gate #3** (validation tests)
6. **Documentation** (🟣 DOCly) → **Gate #4** (validation doc + clôture)

Gates : skill `gate-protocol` (preuves, `GO` / `AJUSTER` / `STOP`, journal des gates dans le plan).
Pas de parallélisation entre phases séparées par un gate ; possible *au sein* d'une phase (skill `parallel-guide`).

🚀 **Lancement** : `claude --agent MAINa` (MAINa agent principal, gates interactifs) ou `/maina <besoin>`.
Travail ciblé : `/arcos`, `/devon`, `/qalvin`, `/docly` `<demande>` · aide : `/maina-help`.
Harnais installé comme plugin `prisme` : préfixer agents et commandes (`claude --agent prisme:MAINa`,
`/prisme:maina`, `/prisme:arcos`…).

---

## 📋 Plans d'Action

- **Plan** : `docs/plans/<NO>_<slug>.plan.md` · **Rapports** : `docs/plans/<NO>_reports/PHASE_N_*.md`
- **Index** (plans + statut global uniquement) : `docs/plans/README.md` · **Guide** : `.claude/PLANS.md`

---

## 📐 Conventions par rôle

Chaque agent précharge son skill `conventions-<rôle>` (`.claude/skills/conventions-{orchestrator,architect,dev,qa,doc}/SKILL.md`),
prioritaire sur le générique : stack, commandes, nommage, tests, documentation.

Les conventions détaillées vivent dans ces fichiers de rôle ; ce fichier ne garde que le contexte global.

---

## 📱 Présentation du Projet

**domoticz-mobile** — app mobile React Native/Expo pilotant équipements domotiques via serveur [Domoticz](https://www.domoticz.com/). Cible Android + Web. UI français.

**Stack** : Expo SDK ~56.0.24 · React 19.2.3 · React Native 0.85.3 · TypeScript ~6.0.3 strict · expo-router ~56.2.22 · expo-screen-orientation ~56.0.5 · Jest 29 (preset `react-native`) · ESLint 9.39.1 (flat config)

---

## Commandes

```bash
npm start                                   # Metro Expo Go (sans SSL)
npm run android                             # Build natif Android + lancement (avec SSL)
npm run web                                 # Lancer navigateur
npm test                                    # Jest mode watch
npm test -- path/to/file.test.tsx           # Un fichier précis
npm test -- --watchAll=false --coverage     # CI + couverture
npm run lint                                # ESLint via Expo
npm run typecheck                           # Vérif TypeScript stricte
npm run validate:expo                       # Gate obligatoire pré-PR (expo-doctor)
```

---

## Architecture

Flux : `UI (5 onglets) → Controllers → Services (ClientHTTP) → Serveur Domoticz`, état global via `DomoticzContextProvider`.

```
app/
  (tabs)/          # 5 écrans : Favoris, Lumières, Volets, Températures, Maison
  components/      # *.component.tsx — composants écran
  controllers/     # *.controller.tsx — pont UI/services
  services/        # ClientHTTP.service.ts, DataUtils, DomoticzContextProvider
  models/          # Classes TS immuables (Device, Light, Blind, Thermostat...)
  enums/           # APIconstants, Colors, DomoticzEnum, TabsEnums
components/        # UI partagée (AppHeader, ConnectionBadge, Icon*, ThemedText…)
hooks/             # use*.ts (useTabletLayout, useResponsiveColumns, AndroidToast…)
```

Détails complets : `docs/ARCHITECTURE.md`, `docs/API.md`, `docs/TESTING.md`.

---

## Conventions transverses

- Nommage : `*.component.tsx`, `*.controller.tsx`, `*.service.ts`, `*.model.ts`, `*.enum.ts` ; écrans `app/(tabs)/*.tab(s).tsx` ; hooks `use*.ts` ; tests `__tests__/*.test.ts(x)`
- Modèles = classes TS `readonly`, pas interfaces
- État global via `useContext(DomoticzContext)` — jamais prop drilling
- Labels métier UI FR : "Allumé/Éteint", "Ouvert/Fermé", "Déconnecté", "Mixte" — jamais "On/Off"
- Thème sombre uniquement
- Logs via `Logger` (jamais `console.*`, ESLint `no-console`) ; erreurs via `handleError()` ; réseau via `callDomoticz()` uniquement ; alias `@/` = racine
- Mocks natifs/globaux de test centralisés dans `jest.setup.ts`
- Responsive : téléphone (< 600dp) = référence, ne jamais modifier son rendu ; tablette (plus petit côté ≥ 600dp) verrouillée paysage, onglets Lumières+Volets / Températures+Maison fusionnés sur 2 colonnes (`hooks/useTabletLayout.ts`, `app/services/TabGroups.service.ts`) — ADR-013/014, `docs/ARCHITECTURE.md` § Responsive

---

## 🕸️ Outils d'analyse (Graphify, Archify)

- **Graphify** : graphe dans `graphify-out/` (local, ignoré par git). Question structurelle (impact, appelants, liens
  doc ↔ code) → graphe d'abord ; skill **`prisme:graphify-usage`**, valeurs projet dans `conventions-<rôle>`.
  Graphe = carte, pas vérité. Graphe ancien ou fin de plan → mise à jour **proposée** au 👤.
- **Archify** : non installé ; skill **`prisme:archify-usage`**. Installation proposée au 👤 si une analyse
  d'architecture aurait servi.

---

## État du Projet et Points d'Attention

- CI : GitHub Actions (lint + tests + coverage) + job `sonarqube-scan` (SonarCloud, aussi sur PR vers `main`/`develop`)
- Quality Gate SonarCloud « Budget-Quality Gate » (new code) : notes fiabilité/sécurité/maintenabilité A, duplication ≤ 3 %, hotspots 100 % revus. Pas de condition couverture (seuils couverture = cibles ci-dessous + ADR-009)
- Couverture cible : controllers 100%, services ≥90%, composants ≥70%, modèles ≥85%
- Pas de tests E2E/intégration actuellement
- Renovate : patches auto-merge, majors en draft PR

---

## Vérification qualité SonarCloud (avant PR)

Projet `vzwingma_domotique-mobile`, organisation `vzwingma-github` (`sonar-project.properties`, sources `app`, `components`, `hooks`).

Toute PR (code, tests, config analysée) :

1. Attendre fin job `sonarqube-scan` (`.github/workflows/ci.yml`) sur la PR.
2. Via **MCP SonarCloud** : Quality Gate PR (`get_project_quality_gate_status`, `projectKey=vzwingma_domotique-mobile`, `pullRequest=<n>`) + issues ouvertes PR (`search_sonar_issues_in_projects`, `projects=["vzwingma_domotique-mobile"]`, `pullRequestId=<n>`) + hotspots non revus.
3. Gate KO ou nouvelle issue : corriger dans PR ou justifier dans description PR. ⛔ Jamais modifier Quality Gate partagée ni passer issue « won't fix » / « false positive » sans accord développeur.
4. Citer résultat (statut Gate, nb issues) dans message fin / description PR / rapport de phase.

MCP absent de la session → repli API `sonarcloud.io` (publique, `api.sonarcloud.io` non utilisé) :

```bash
curl -s "https://sonarcloud.io/api/qualitygates/project_status?projectKey=vzwingma_domotique-mobile&pullRequest=<n>"
curl -s "https://sonarcloud.io/api/issues/search?componentKeys=vzwingma_domotique-mobile&pullRequest=<n>&resolved=false"
curl -s "https://sonarcloud.io/api/hotspots/search?projectKey=vzwingma_domotique-mobile&pullRequest=<n>&status=TO_REVIEW"
```

Aucun des deux accessible → le dire. Jamais annoncer vérification non exécutée. PR docs seules (`*.md`, `.claude/`) : Gate souvent OK sans nouveau code, citer quand même statut.

---

## 🗜️ Compact instructions

Lors d'un `/compact` (ou compaction automatique) en session de Plan d'Action, conserver en ≤ 200 mots :
plan courant (numéro, titre, statut), phase active + tâches restantes + agent, décisions validées (gates),
questions ouvertes, prochaine action. Supprimer : détail des tâches ✅, confirmations courtes, lectures de
fichiers et sorties de commandes sans résultat durable.

---

## 🔐 Règles absolues

Tous agents respectent, sans exception ni dérogation :

- ⛔ JAMAIS supprimer fichiers/répertoires (`rm`, `rmdir`, `del`, `Remove-Item`…)
- ⛔ JAMAIS commandes SQL destructives (`DROP`, `TRUNCATE`, `DELETE` sans `WHERE`)
- ⛔ JAMAIS commande git irréversible (`git clean`, `git reset --hard`, `push --force`, `branch -D`, `stash drop`, `checkout --`, `restore`)
- ⛔ JAMAIS modifier fichiers hors périmètre de la tâche (ni hors de son rôle)

En cas de doute → demander confirmation au 👤 Développeur humain. Opération voulue mais bloquée → le 👤 l'exécute lui-même.

**Application déterministe** (pas seulement déclarative) :
- `.claude/settings.json` → `permissions.deny` (commandes destructives Bash/PowerShell, fichiers sensibles, fichiers `.env*` en `Read()`/`Edit()`) ; `ask` pour `git rm`.
- Hook `PreToolUse` `guard.sh` fourni par le plugin `prisme` → bloque les formes que les règles ne voient pas (`sh -c "rm …"`, `/bin/rm`, `git -C . reset --hard`, SQL) et les **frontières de rôle** (`role-boundaries.conf` du plugin ; surcharge possible via `.claude/hooks/role-boundaries.conf`).
