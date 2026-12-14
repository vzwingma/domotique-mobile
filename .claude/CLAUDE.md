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

Détails et configuration : `.claude/agents/README.md`. Les sous-agents ne s'adressent pas au 👤 : questions +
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

<!-- claude-only -->
🚀 **Lancement** : `claude --agent MAINa` (MAINa agent principal, gates interactifs) ou `/maina <besoin>`.
Travail ciblé : `/arcos`, `/devon`, `/qalvin`, `/docly` `<demande>` · aide : `/maina-help`.
<!-- /claude-only -->
<!-- copilot-only
🚀 **Lancement** : agent **MAINa** dans le chat, ou `/maina <besoin>` · aide : `/maina-help`.

**Cible vérifiée** : GitHub Copilot CLI uniquement. VS Code et cloud agent sont hors périmètre. La source
reste `.claude/` ; la projection est générée par `scripts/sync-claude-to-github.ps1`, puis contrôlée avec
`-Check`. Les skills sont chargées selon pertinence, donc chaque profil généré porte une consigne explicite
de chargement.
-->

---

## 📋 Plans d'Action

- **Plan** : `docs/plans/<NO>_<slug>.plan.md` · **Rapports** : `docs/plans/<NO>_reports/PHASE_N_*.md`
- **Index** (plans + statut global uniquement) : `docs/plans/README.md` · **Guide** : `.claude/PLANS.md`

---

## 📐 Conventions par rôle

<!-- claude-only -->
Chaque agent précharge son skill `conventions-<rôle>` (`.claude/skills/conventions-{orchestrator,architect,dev,qa,doc}/SKILL.md`),
prioritaire sur le générique : stack, commandes, nommage, tests, documentation.
<!-- /claude-only -->
<!-- copilot-only
Chaque agent lit son fichier `.claude/instructions/<rôle>.instructions.md` (`orchestrator`, `architect`, `dev`, `qa`, `doc`).
-->

Les conventions détaillées vivent dans ces fichiers de rôle ; ce fichier ne garde que le contexte global.

---

## 📱 Présentation du Projet

**domoticz-mobile** — app mobile React Native/Expo pilotant équipements domotiques via serveur [Domoticz](https://www.domoticz.com/). Cible Android + Web. UI français.

**Stack** : Expo SDK ~56.0.23 · React 19.2.3 · React Native 0.85.3 · TypeScript strict · expo-router ~56.2.21 · expo-screen-orientation ~56.0.5 · Jest 29 (preset `react-native`) · ESLint 9.39.1 (flat config)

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
```

Détails complets : `docs/ARCHITECTURE.md`, `docs/API.md`, `docs/TESTING.md`.

---

## Conventions transverses

- Nommage : `*.component.tsx`, `*.controller.tsx`, `*.service.ts`, `*.model.ts`, `*.enum.ts`
- Modèles = classes TS `readonly`, pas interfaces
- État global via `useContext(DomoticzContext)` — jamais prop drilling
- Labels métier UI FR : "Allumé/Éteint", "Ouvert/Fermé", "Déconnecté", "Mixte" — jamais "On/Off"
- Thème sombre uniquement
- Responsive : téléphone (< 600dp) = référence, ne jamais modifier son rendu ; tablette (plus petit côté ≥ 600dp) verrouillée paysage, onglets Lumières+Volets / Températures+Maison fusionnés sur 2 colonnes (`hooks/useTabletLayout.ts`, `app/services/TabGroups.service.ts`) — ADR-013/014, `docs/ARCHITECTURE.md` § Responsive

---

## État du Projet et Points d'Attention

- CI : GitHub Actions (lint + tests + coverage) + job `sonarqube-scan` (SonarCloud, aussi sur PR vers `main`/`develop`)
- Quality Gate SonarCloud « Budget-Quality Gate » (new code) : notes fiabilité/sécurité/maintenabilité A, duplication ≤ 3 %, hotspots 100 % revus. Pas de condition couverture (seuils couverture = cibles ci-dessous + ADR-009)
- Couverture cible : controllers 100%, services ≥90%, composants ≥70%, modèles ≥85%
- Pas de tests E2E/intégration actuellement
- Renovate : patches auto-merge, majors en draft PR

---

## 🗜️ Compact instructions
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

## Règle obligatoire MAINa — Plan + ADR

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
- ⛔ **Respect ABSOLU `.copilotignore`** : jamais lire, rechercher, écrire, exécuter ni référencer les fichiers listés ; jamais contourner (chemins alternatifs, symlinks, reconstitution)

En cas de doute → demander confirmation au 👤 Développeur humain. Opération voulue mais bloquée → le 👤 l'exécute lui-même.

<!-- claude-only -->
**Application déterministe** (pas seulement déclarative) :
- `.claude/settings.json` → `permissions.deny` (commandes destructives Bash/PowerShell, fichiers sensibles, chemins `.copilotignore` en `Read()`/`Edit()`) ; `ask` pour `git rm`.
- Hook `PreToolUse` `.claude/hooks/guard.sh` → bloque les formes que les règles ne voient pas (`sh -c "rm …"`, `/bin/rm`, `git -C . reset --hard`, SQL), les écritures dans `.copilotignore`, et les **frontières de rôle** (`.claude/hooks/role-boundaries.conf`).
<!-- /claude-only -->