# Customisations Talan

Ce fichier recense **tout ce que ce fork ajoute ou modifie par rapport au
projet parent [DISIC/Ara](https://github.com/DISIC/Ara)**, pour ne pas
perdre le fil à mesure qu'on ajoute des choses et pour savoir à quoi faire
attention lors d'un prochain `git pull` / merge depuis l'upstream.

Le remote `disic` pointe vers `https://github.com/DISIC/Ara.git`. Pour
resynchroniser :

```bash
git fetch disic main
git checkout -b sync/disic-upstream main
git merge disic/main
# vérifier les conflits, builder, tester, puis merger dans main
```

Une entrée par customisation, dans l'ordre chronologique (la plus récente
en premier). Voir le template en bas de fichier.

---

## Déploiement Upsun (infra)

**Date** : mise en place initiale du fork (avant le suivi de ce fichier)

**Pourquoi** : le projet upstream déploie sur Scalingo ; nous déployons sur
Upsun.

**Fichiers propres au fork** :

- `.upsun/config.yaml` — définition des apps `api`/`frontend`, hooks de
  build/déploiement, routes, variables d'environnement
- `Dockerfile.api`, `Dockerfile.app` — **supprimés** lors du merge DISIC du
  2026-09-02 (DISIC les a retirés en migrant vers Scalingo). Sans impact :
  Upsun ne les utilisait pas (type `nodejs:22`, pas de build Docker custom).

**Risque de conflit au prochain pull** : faible. ll s'agit de fichiers
propres au fork (`.upsun/`), absents chez DISIC — un merge ne peut pas
entrer en conflit dessus. Rester vigilant si DISIC modifie sa propre
structure de déploiement de façon à toucher des fichiers partagés
(`package.json`, scripts racine).

---

## Mot de passe par rapport + restriction IP admin

**Date** : 2026-09-02

**Branche** : `feature/report-password-ip-restriction`

**Pourquoi** : le Basic Auth d'Upsun (`http_access`) protégeait tout
l'environnement, mais entrait en conflit avec le header `Authorization`
utilisé par le login applicatif (JWT Bearer) — impossible de rester
connecté avec le Basic Auth actif. Objectif : séparer les deux besoins

- accès admin/édition réservé à l'IP fixe de l'équipe
- accès aux rapports protégé par un mot de passe par rapport, sans
  dépendre du header `Authorization`

**Fonctionnalités ajoutées** :

1. **Mot de passe par rapport** — chaque audit reçoit un mot de passe
   aléatoire lisible (ex: `renard-tulipe-42`) à la création, régénérable
   depuis "Paramètres de l'audit". Protège `/rapport`, la déclaration et
   l'export CSV via un cookie signé (HMAC, scopé au `consultUniqueId`),
   indépendant du header `Authorization`.
2. **Restriction IP admin** — nouveau guard `IpAllowlistGuard` (décorateur
   `@IpRestricted()`) appliqué aux routes `/api/audits*` (création
   incluse), `/api/auth*`, `/api/profile*`. Contrôlé par la variable
   d'env `ADMIN_IP_ALLOWLIST` (liste d'IP séparées par des virgules ;
   vide = pas de restriction, pratique en local/dev).

**Fichiers ajoutés (propres au fork, aucun risque de conflit)** :

- `confiture-rest-api/src/audits/report-password.util.ts`
- `confiture-rest-api/src/audits/report-access.guard.ts`
- `confiture-rest-api/src/audits/dto/requests/unlock-report.dto.ts`
- `confiture-rest-api/src/auth/ip-allowlist.guard.ts`
- `confiture-rest-api/src/auth/ip-restricted.decorator.ts`
- `confiture-web-app/src/components/audit/ReportPasswordManager.vue`
- `confiture-web-app/src/pages/report/ReportPasswordPage.vue`
- `confiture-rest-api/prisma/migrations/20260902180000_add_report_password/`

**Fichiers existants modifiés (risque de conflit si DISIC touche les
mêmes zones)** :

- `confiture-rest-api/prisma/schema.prisma` — ajout du champ
  `Audit.reportPassword`
- `confiture-rest-api/src/audits/audit.service.ts` — génération du mot de
  passe à la création/duplication + méthodes
  `regenerateReportPassword`/`getReportPasswordByConsultId`
- `confiture-rest-api/src/audits/audits.controller.ts` — décorateur
  `@IpRestricted()` + endpoint `PUT /:uniqueId/report-password`
- `confiture-rest-api/src/audits/reports.controller.ts` — guard
  `ReportAccessGuard` + endpoints `lock-status`/`unlock`
- `confiture-rest-api/src/audits/prisma-selects.ts`,
  `dto/entities/audit.dto.ts` — exposition de `reportPassword`
- `confiture-rest-api/src/auth/auth.controller.ts`,
  `create-account.controller.ts`, `password-reset.controller.ts`,
  `update-email.controller.ts`,
  `confiture-rest-api/src/profile/profile.controller.ts` — décorateur
  `@IpRestricted()`
- `confiture-rest-api/src/main.ts` — `trust proxy` + `cookie-parser`
- `confiture-rest-api/src/config-validation-schema.ts` — variable
  `ADMIN_IP_ALLOWLIST`
- `confiture-web-app/src/router.ts` — garde de navigation
  `reportAccessCheck` + route `report-password`
- `confiture-web-app/src/components/audit/AuditSettingsForm.vue`,
  `pages/audit/AuditSettingsPage.vue` — intégration de
  `ReportPasswordManager`
- `confiture-web-app/src/types/types.ts` — champ `reportPassword`
- `.upsun/config.yaml` — documentation de `ADMIN_IP_ALLOWLIST`

**Nouvelle dépendance** : `cookie-parser` (+ `@types/cookie-parser`) dans
`confiture-rest-api`.

**À configurer sur Upsun avant/après déploiement** :

- Variable `ADMIN_IP_ALLOWLIST=IP_VPN_TALAN_REDACTED` (IP fixe Talan)
- Une fois validé : désactiver le Basic Auth Upsun (`http_access`), la
  protection est désormais gérée par l'application

**Statut** : testé en local (ddev) de bout en bout, en attente de MR/merge
et de déploiement.

## Fix build Upsun cassé par le passage de DISIC à scripts/build.sh

**Date** : 2026-09-03

**Pourquoi** : après le merge de sync/disic-upstream + feature/ddev +
feature/report-password-ip-restriction dans `main`, les deux builds Upsun
(`api` et `frontend`) échouaient avec ~125 erreurs `Cannot find module
'../generated/prisma/client'`. Cause : DISIC a remplacé son ancien
`postinstall` (`yarn copytypes && yarn workspace confiture-web-app run
generate:rgaa`, qui générait implicitement le client Prisma à chaque `yarn
install`) par un script explicite `scripts/build.sh` (nouveau, orchestre
tout : copytypes, RGAA, build de tous les workspaces, puis déplace
`confiture-web-app/dist` dans `confiture-rest-api/client`). Nos hooks
Upsun appelaient encore juste `yarn install --immutable` puis le build de
chaque workspace, sans jamais déclencher `prisma generate`.

**Fix** : ajout de `corepack yarn copytypes` (génère le client Prisma +
`confiture-api.ts`) dans les deux hooks `build` de `.upsun/config.yaml`,
avant le build de chaque workspace. Ne nécessite pas de connexion DB
(`prisma generate` n'a besoin que du schéma).

**⚠️ Point d'architecture à surveiller** : DISIC déploie désormais en
**un seul process** — `ServeStaticModule` sert le frontend buildé
(`confiture-rest-api/client`) directement depuis l'API NestJS
(`Procfile`: `web: node confiture-rest-api/dist/main.js`), plus de split
front/back séparé. Notre `.upsun/config.yaml` garde volontairement les
**deux apps séparées** (`api` + `frontend`) — ça fonctionne avec le fix
ci-dessus, mais on divergera un peu plus à chaque sync DISIC tant qu'on
n'aura pas décidé si on migre vers leur modèle à un seul process
(plus simple à maintenir en sync, mais plus gros chantier de migration
Upsun) ou si on garde le split (plus proche de notre historique, mais
il faudra re-vérifier ce genre de script à chaque gros sync).

**Fichiers modifiés** :

- `.upsun/config.yaml` — ajout de `corepack yarn copytypes` aux 2 hooks
  `build`

**Statut** : corrigé et testé en local (ddev, build à partir d'un état
propre). En attente de commit/push/déploiement.

## Message de contact des notifications d'erreur (ARA-4)

**Date** : 2026-10-15
**Branche** : `hichemChair/fix-session-expired-error`

**Pourquoi** : les notifications d'erreur (par exemple après expiration de
la session) renvoyaient vers l'adresse DISIC `ara@design.numerique.gouv.fr`.
Sur l'instance Talan, elles affichent : « Réessayez. Si le problème
persiste, contactez Talan. »

## **Fichiers ajoutés (propres au fork)** :

Aucun.

## **Fichiers existants modifiés (risque de conflit)** :

- `confiture-web-app/src/enums.ts` : `DEFAULT_NOTIFICATION_ERROR_DESCRIPTION`
  et `FileMessage.UNKNOWN_ERROR`
- `confiture-web-app/src/pages/account/ResetPasswordPage.vue` : notification
  d'échec de mise à jour du mot de passe

L'adresse DISIC reste dans les pages d'erreur, les pages compte, la page
avis et les emails de l'API (hors périmètre du ticket).

**Configuration à prévoir** : aucune.

**Statut** : en revue.

---

## Raccourci ⌘/Ctrl + ⇧ + M pour le passage de code (Tiptap)

**Date** : 2026-09-21
**Branche** : `feature/tiptap-code-shortcut`

**Pourquoi** : demande de François N, raccourci en plus du `Mod-e` natif de
Tiptap (⌘/Ctrl + E), qui reste actif.

**Fichiers ajoutés (propres au fork)** :

- `confiture-web-app/src/components/tiptap/extensions/CodeShortcutExtension.ts`

**Fichiers existants modifiés (risque de conflit)** :

- `confiture-web-app/src/components/tiptap/tiptap-extensions.ts` : ajout de
  `CodeShortcutExtension` dans `getTiptapEditorExtensions()`

---

## Export des erreurs en tickets Jira (CSV)

**Date** : 2026-09-21
**Branche** : `feature/export-jira-csv`

**Pourquoi** : importer les erreurs d'un audit dans Jira Cloud, un ticket par
erreur. Export généré côté front, sans nouvel endpoint. Code isolé dans
`src/talan/jira-export/`. Il importe des éléments DISIC (`../../types`,
`../../utils`, `../../criteria`, stores, `StepCard`) : si DISIC les renomme,
le build casse et l'import est à corriger.

**Fichiers ajoutés (propres au fork)** :

- `confiture-web-app/src/talan/jira-export/`

**Fichiers existants modifiés (risque de conflit)** :

- `confiture-web-app/src/components/audit/AuditGenerationHeader.vue` : import et
  `<li class="dropdown-item">` contenant `<JiraExportMenuItem>` dans le menu
  Actions (le composant ne rend que le bouton, le `<li>` reste côté liste)
- `confiture-web-app/src/pages/audit/AuditOverviewPage.vue` : import + balise
  `<JiraExportStep>` dans la synthèse

---

## Suppression du bandeau de questionnaire

**Date** : 2026-10-23

**Branche** : `feature/ARA-9-masquer-bandeau-questionnaire`

**Pourquoi** : ticket ARA-9. Le bandeau « Vos avis nous sont précieux… »
renvoie vers le formulaire de retours de DISIC, sans intérêt pour la version
Talan. Il s'affichait sous l'en-tête de toutes les pages, rapports compris.
Le bandeau est retiré, la page de retours (`FeedbackPage.vue`) et ses autres
liens restent en place.

**Fichiers existants modifiés (risque de conflit)** :

- `confiture-web-app/src/App.vue` : suppression du bloc `fr-notice` et de sa
  logique (`showFeedbackNotice`, `closeFeedbackNotice`, clé localStorage
  `ara:hide-feedback-notice`). Si DISIC modifie ce bandeau, le merge
  conflictera : garder la suppression.

**Statut** : en cours.

---

## Onglet « Statistiques » du rapport

**Date** : 2026-10-23

**Branche** : `feature/ARA-7-statistiques-rapport`

**Pourquoi** : ticket ARA-7. Nouvel onglet « Statistiques » en dernière
position du rapport, avec les statistiques de fin d'audit : résultat global
(anneau C / NC et note de calcul), résultats par thématique (tableau et
histogramme), statistiques par page (éléments transverses inclus, % C par
palier : moins de 50 %, 50 à 99 %, 100 %), quick wins et impacts sur
l'usager. Tout est calculé côté front à partir des résultats du rapport, sans
changement d'API. Graphiques en SVG et CSS, sans nouvelle dépendance, avec un
motif en plus de la couleur pour chaque série.

**Fichiers ajoutés (propres au fork)** :

- `confiture-web-app/src/components/report/getReportStatistics.ts` : calculs
- `confiture-web-app/src/components/report/ReportStatistics.vue` : onglet
- `confiture-web-app/src/components/report/statistics/` : tableaux,
  anneau, histogramme, légende et palette des séries

**Fichiers existants modifiés (risque de conflit)** :

- `confiture-web-app/src/enums.ts` : libellé et slug de l'onglet
- `confiture-web-app/src/pages/report/ReportPage.vue` : ajout de l'onglet

**Statut** : en recette.

---

## Filtre par critère dans le détail des non-conformités

**Date** : 2026-10-23

**Branche** : `feature/ARA-8-filtre-critere-rapport`

**Pourquoi** : ticket ARA-8. Dans le rapport, onglet « Détails des
non-conformités », pouvoir n'afficher que les erreurs de certains critères.
Nouveau filtre « Critère » sous les filtres existants : cases à cocher dans un
accordéon DSFR (le DSFR n'a pas de liste déroulante à sélection multiple).
Seuls les critères ayant au moins une erreur affichée par les autres filtres
sont proposés, libellés `6.1 (3 non-conformités)` et triés par numéro ; un
critère coché reste visible, même à 0, pour pouvoir le décocher.

**Fichiers existants modifiés (risque de conflit)** :

- `confiture-web-app/src/components/report/ReportErrors.vue` : état
  `criteriumFilters`, options calculées, bloc du filtre, réinitialisation.
- `confiture-web-app/src/components/report/getReportErrors.ts` : nouveau
  paramètre optionnel `criteriumFilters` et helper `getCriteriumKey`.
- `cypress/e2e/report/report.cy.ts` : test « User can filter errors by
  criterium ».

**Statut** : en cours.

---

## Flag « Doublon potentiel » sur les erreurs

**Date** : 2026-10-30

**Branche** : `feature/ARA-10-flag-doublon`

**Pourquoi** : ticket ARA-10. Marquer une erreur comme doublon potentiel, sur le
modèle de « Facile à corriger » : case à cocher dans l'audit, étiquette et filtre
de masquage dans le rapport, colonne dans le tableau des quick wins, colonne,
label et ligne de description dans l'export Jira. Dépend des entrées « Onglet
Statistiques » et « Export des erreurs en tickets Jira ».

**Fichiers ajoutés (propres au fork)** :

- `confiture-rest-api/prisma/migrations/20261030120000_add_potential_duplicate_to_not_compliant_item/`

**Fichiers existants modifiés (risque de conflit)** :

- `confiture-rest-api/prisma/schema.prisma` : champ `potentialDuplicate` de
  `NotCompliantItem`
- `confiture-rest-api/src/audits/` : `audit.service.ts`, `prisma-selects.ts`,
  DTO et service des `not-compliant-items`, `dto/audit-report.dto.ts`,
  `dto/entities/not-compliant-item.dto.ts`, `dto/requests/update-results.dto.ts`
- `confiture-web-app/src/components/audit/` : `CriteriumNotCompliantItem.vue`,
  `CriteriumNotCompliantAccordion.vue`
- `confiture-web-app/src/components/report/` : `ReportErrorCriterium.vue`,
  `ReportErrors.vue`, `getReportErrors.ts`
- `confiture-web-app/src/store/results.ts`

**Statut** : en cours.

---

## Date de la version Ara réutilisée dans le pied de page

**Date** : 2026-11-09

**Pourquoi** : retour du juridique Talan (06/11/2026). Les mentions du pied de
page identifient déjà Ara, la licence Etalab 2.0 et DesignGouv, mais la Licence
Ouverte 2.0 exige en plus « la date de la dernière mise à jour de l'Information
réutilisée » (voir `LICENCES.md`). Le pied de page affiche donc désormais
« basé sur la solution Ara, version du 17/09/2026 » — date du dernier commit
DISIC présent dans `main` (`f807c98`, repris par le merge `5a194b9` du
21/09/2026), et non la date de notre merge.

**Fichiers existants modifiés (risque de conflit)** :

- `confiture-web-app/src/components/layout/SiteFooter.vue` : constante
  `araVersionDate` et date dans la phrase de mention. Risque faible, la phrase
  est déjà une customisation Talan.
- `.upsun/config.yaml` : variable de build `VITE_ARA_UPSTREAM_DATE` de l'app
  `frontend`.

**Configuration à prévoir** : `VITE_ARA_UPSTREAM_DATE` est versionnée dans
`.upsun/config.yaml` (date publique, pas de secret), donc rien à créer sur
Upsun. En local, la variable est facultative : le composant retombe sur la même
date en dur si elle est absente, pour qu'une mention légale ne puisse pas
disparaître ou s'afficher `undefined`. **À mettre à jour à chaque merge DISIC**
(voir la procédure de resynchronisation en haut de ce fichier).
## Synchro DISIC de décembre 2026 (ARA-19)

**Date** : 2026-12-08

**Branche** : `feature/ARA-19-synchro-disic` (et `feature/ARA-19-synchro-disic-preprod` pour la preprod)

**Pourquoi** : ticket ARA-19. Récupérer les 27 commits DISIC publiés depuis la
synchro de septembre (jusqu'à `a01cb575`) sans casser nos personnalisations :
Node 24, NestJS 12, TypeScript 6, Cypress 16, correctif du filtre impact
(#1665), cache de la liste des audits (#1626), redirection des paramètres
(#1621), ancres des erreurs par identifiant (#1598), microtypographie.

**Conflits et décisions** :

- Pages statiques de l'État (`MissingAuditPage`, `AccessibilityPage`,
  `ContactPage`, `LegalPage`, `PrivacyPage`) : gardées supprimées, comme depuis
  la PR #7.
- `App.vue` : notre version (pas de bandeau questionnaire, fil d'Ariane).
- `SiteFooter.vue` : notre pied de page Talan.
- `enums.ts` : notre message « contactez Talan » (ARA-4).
- `ReportErrorCriterium.vue` : ancre DISIC `<section>_<id>` et notre condition
  sur le badge doublon (ARA-10).
- `yarn.lock` : celui de DISIC, réconcilié par `yarn install`.

**Fichiers du fork modifiés pour suivre DISIC** :

- `.ddev/config.yaml` : Node 24.22.1
- `.upsun/config.yaml` : `nodejs:24` pour les apps `api` et `frontend`
  (version active chez Upsun). La commande de démarrage
  `node confiture-rest-api/dist/main` reste valable.
- `.github/workflows/e2e.yml` (fichier DISIC) : le job ne tourne que sur
  `DISIC/Ara`. Sur le fork, il échouerait faute de secrets S3, et 9 tests sur
  92 visent des éléments que nous avons retirés (pages de l'État, lien « Mes
  audits » de l'en-tête) ou relèvent un défaut ARIA de notre en-tête
  (`aria-prohibited-attr` sur `#modal-navigation-header`).

**Vérifications** : build front et API, `vue-tsc`, lint, lint des styles,
`yarn install --immutable`. Suite Cypress DISIC : 83/92, les 9 échecs viennent
des personnalisations ci-dessus. Recette navigateur des fonctionnalités du fork
(mot de passe du rapport, statistiques, filtres critère et doublon, export
Jira, pied de page, fil d'Ariane) : OK.

**Date de la version Ara dans le pied de page (ARA-17)** : passée au
25/11/2026, date du dernier commit DISIC repris (`a01cb575`), dans
`.upsun/config.yaml` (`VITE_ARA_UPSTREAM_DATE`) et dans la valeur de repli de
`SiteFooter.vue`.

**À surveiller à la prochaine synchro** : grand refacto de l'API et découpage
du schéma Prisma (DISIC #1612, #1669, #1678, #1682), partage des audits et
liens privés (#1450, proche du mot de passe des rapports), choix de la version
RGAA 5 (#1670, proche d'ARA-11).
## Entêtes collantes dans les tableaux de statistiques

**Date** : 2026-12-08

**Branche** : `feature/ARA-12-entetes-stats-sticky`

**Pourquoi** : ticket ARA-12. Dans l'onglet « Statistiques » du rapport, garder
les entêtes de colonnes visibles pendant la lecture des tableaux longs. À partir
de 48rem de large, elles se collent sous la barre d'onglets au défilement de la
page. En dessous, le tableau garde son défilement horizontal DSFR : il est alors
limité à 70vh de haut et l'entête se colle en haut du tableau. Dépend de l'entrée
« Onglet Statistiques du rapport ».

**Fichiers ajoutés (propres au fork)** : aucun.

**Fichiers existants modifiés (risque de conflit)** :

- `confiture-web-app/src/components/audit/AraTabs.vue` : mesure la hauteur de la
  barre d'onglets et l'expose au panneau dans la variable CSS
  `--tabs-sticky-bottom`
- `confiture-web-app/src/components/report/ReportStatistics.vue` (fichier du
  fork) : styles des entêtes collantes

**Statut** : en cours.

---

## Copier le mot de passe du rapport depuis l'édition de l'audit

**Date** : 2026-12-08

**Branche** : `feature/ARA-15-copier-mot-de-passe-rapport`

**Pourquoi** : ticket ARA-15. Dans le menu « Actions » de la page d'édition d'un
audit, un bouton « Copier le mot de passe du rapport » sous « Consulter le
rapport », pour transmettre le mot de passe sans passer par les paramètres de
l'audit. Réutilise `CopyButton` comme le tableau de bord ; masqué si l'audit n'a
pas de mot de passe. Dépend de l'entrée « Mot de passe par rapport ».

**Fichiers ajoutés (propres au fork)** : aucun.

**Fichiers existants modifiés (risque de conflit)** :

- `confiture-web-app/src/components/audit/AuditGenerationHeader.vue` : entrée de
  menu et import de `CopyButton`
- `confiture-web-app/src/components/audit/ReportPasswordManager.vue` (fichier du
  fork) : met à jour l'audit en cache après régénération, sinon le bouton
  copierait l'ancien mot de passe

**Statut** : en cours.

---

## Template pour une nouvelle entrée

```markdown
## Nom de la fonctionnalité

**Date** :
**Branche** :

**Pourquoi** :

## **Fichiers ajoutés (propres au fork)** :

## **Fichiers existants modifiés (risque de conflit)** :

**Nouvelle dépendance** (le cas échéant) :

**Configuration à prévoir** (variables d'env, Upsun...) :

**Statut** :
```
