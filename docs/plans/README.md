# 📌 Index des Plans d'Action

Guide complet du format : `.claude/PLANS.md`

---

## Plans actifs

| N° | Nom | Statut | Objectif |
|---|---|---|---|

---

## Plans archivés

| N° | Nom | Statut | Objectif |
|---|---|---|---|
| 001 | [Modernisation technique front-end](./001_modernisation-technique-frontend.plan.md) | ✅ Complété (2026-07-08) | Socle technique, versions & obsolescence, compilation & déploiement CI/CD |
| 002 | [Synchronisation dépendances Expo](./002_synchronisation-dependances-expo.plan.md) | ✅ Complété (2026-07-28) | Faire cesser les échecs du gate `expo-doctor` en CI via workflow planifié `expo install --fix` |
| 003 | [Layout tablette (grille responsive par breakpoint)](./003_layout-tablette.plan.md) | ✅ Complété (2026-09-16) | Grille 1/2/3 colonnes (Favoris, Lumières/Volets, Températures) + cadran Thermostat redimensionnable, pour usage Samsung Galaxy Tab S6 |
| 004 | [Tablette paysage — onglets fusionnés](./004_tablette-paysage-onglets-fusionnes.plan.md) | ✅ Complété (2026-10-01) | Tablette verrouillée paysage, onglets Lumières+Volets et Températures+Maison fusionnés sur 2 colonnes, téléphone inchangé |
| 005 | [Remédiation CI TypeScript (ex-AP-002)](./005_typescript-ci-remediation.plan.md) | ✅ Complété (2026-05-07) | Rétablir un typage compilable pour `npx tsc --noEmit` en CI — migré depuis `.github/plans/` |
| 006 | [Remédiation SonarCloud (ex-AP-003)](./006_sonarcloud-remediation.plan.md) | ✅ Complété (2026-05-07) | Maintenabilité + fiabilité SonarCloud — migré depuis `.github/plans/` |
| 007 | [Fix race condition post-commande (ex-AP-004)](./007_fix-race-condition-post-commande.plan.md) | ⏳ Planifié (2026-06-01) | Double refresh décalé après commande — migré depuis `.github/plans/` |
| 008 | [Optimisations FinOps (ex-AP-005)](./008_optimisations-finops.plan.md) | ⏳ Planifié (2026-06-01) | Optimisation coûts agents (post AP-004) — migré depuis `.github/plans/` |
| 009 | [Échelle segmentée du slider volets (ex-AP-006)](./009_echelle-segmentee-slider-volets.plan.md) | ✅ Complété (2026-11-10) | Slider volets previewV à 3 segments (ADR-015) — migré depuis `.github/plans/` |
