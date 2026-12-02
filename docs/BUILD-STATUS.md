# Build status

This repository has no separate roadmap file. The plan is
[ADR 0001](decisions/0001-one-design-system.md) (16 decisions, masters, open items), with
[ADR 0002](decisions/0002-typography.md), [`FORM-IMAGES.md`](FORM-IMAGES.md),
[`REGISTRATION-SUMMARY.md`](REGISTRATION-SUMMARY.md) and [`DATA-TABLE.md`](DATA-TABLE.md). This file records
how far the code has got against that plan. Code is the source of truth; the ADRs are the plan.

## Code audit (2026-12-02)

Audited at `main` commit `3017910` (`origin/main` and `origin/master` both point at it; local `main` is
0 ahead / 0 behind `origin/main`; `package.json` version **1.9.1**). This audit includes static inspection
of source, package/build configuration, tests, CI workflows, release documents and recent git history,
plus the verification recorded below. No application source or infrastructure behavior was changed.
Full evidence and the resume sequence: [`status/2026-12-02-repository-reconciliation.md`](status/2026-12-02-repository-reconciliation.md).
The previous audit (2026-11-23, at `96aa00c`) is in git history: `git show a9006d1:docs/BUILD-STATUS.md`.

**Code-complete: 90%** (20 done, 3 partial, 1 not started, of 24 planned in-repo items).

### Method

- Planned items are the in-repo deliverables of ADR 0001 decisions 1 to 11, 15 and 16, the masters in
  decision 7, the ADR open item on catalogue hosting, ADR 0002, and the component extractions required by
  `FORM-IMAGES.md`, `REGISTRATION-SUMMARY.md` and `DATA-TABLE.md`.
- Decisions 12, 13 and 14 (delete local copies, marketing hub joins, per-platform guard tests) are work in the
  consumer repositories. They are tracked under Adoption below, not in the percentage.
- Each item was checked against `components/`, `brand/`, `index.ts` exports, `catalogue/Catalogue.tsx`,
  `test/`, `scripts/`, `.github/workflows/` and git history.
- Score = (DONE + 0.5 x PARTIAL) / planned = (20 + 1.5) / 24 = 89.6% (rounded 90%).

### Inventory

- 17 component folders (plus `_shared/`). Every folder has its component, CSS, `RULES.md` and one
  `*.test.tsx` (17 of 17). Every component is exported from `index.ts` and rendered in the catalogue.
- Repository-level tests: `test/brand.test.mjs`, `catalogue.test.mjs` (includes axe), `catalogue-assets`,
  `guards.test.mjs` (brand tokens only, no Next.js or CSS framework imports, no runtime deps),
  `package.test.mjs`. CI (`.github/workflows/ci.yml`) runs dist freshness, typecheck, en dash guard and tests.

### Items

| # | Planned item (source) | Status | Evidence |
| --- | --- | --- | --- |
| 1 | Rename to `@127si/design-system` v1.0.0 (ADR 0001 d1) | DONE | `package.json` name; commit `139648d` |
| 2 | Public and admin surfaces (d1) | DONE | `brand/tokens.css:188` `[data-si-surface="admin"]` |
| 3 | Brand kit as top authority, kit assets in repo (d2) | DONE | `brand/kit/README.md`, `brand/assets/manifest.json`, logos, stamps, patterns |
| 4 | TST theme only exception (d3) | DONE | `brand/themes/tst.css` (owner still to confirm palette, see Discrepancies) |
| 5 | Tokens first, `--si-*` only, guard (d4) | DONE | `brand/tokens.css`; `test/guards.test.mjs` "CSS uses brand tokens only" |
| 6 | Tailwind v4 build, compiled CSS shipped (d5) | DONE | `brand/tailwind.css`; `scripts/build.mjs:29` writes `dist/utilities.css` |
| 7 | WCAG 2.1 AA with axe checks (d5) | DONE | axe in `test/catalogue.test.mjs` |
| 8 | No Next.js imports; `LinkComponent` / `ImageComponent` props (d5) | DONE | `AdminShell.tsx`, `TopNav.tsx`, `Footer.tsx`, `HeroCarousel.tsx`, `RegistrationShell.tsx`, `AdminPager.tsx`; guard in `test/guards.test.mjs` |
| 9 | One folder per component with `RULES.md`, test, catalogue (d6) | DONE | 17 of 17 folders; `test/guards.test.mjs` structure check |
| 10 | Admin components from this package (d7) | DONE | `admin-shell`, `admin-page-header`, `admin-card`, `admin-button`, `admin-status-badge`, `admin-table`, `admin-notice`, `admin-toolbar`, `admin-field`, `admin-pager` |
| 11 | Public header from Challenge `SiteHeader.tsx` (d7) | DONE | `components/top-nav/` (v1.3.0) |
| 12 | Public footer from Challenge `SiteFooter.tsx` (d7) | DONE | `components/footer/Footer.tsx`, `BackToTop.tsx` |
| 13 | Hero from Challenge `HeroSlideshow.tsx` (d7) | DONE | `components/hero-carousel/` (v1.3.0 to v1.3.4) |
| 14 | Form shell from Referee registration shell (d7, `FORM-IMAGES.md`) | PARTIAL | `components/registration-shell/`, `registration-step/` exist (v1.4.0). `FORM-IMAGES.md` says the shell takes two pictures (background and header); `RegistrationShell` has only `formHeroSrc` (header). No background picture prop on `main`. The prop was written (`formBackgroundSrc`, "v1.10.0", commit `8768665`) and PR [#39](https://github.com/Schmidt127/127si-admin-design-system/pull/39) shows MERGED, but its base was the stacked branch `docs/changelog-and-releasing`, merged 3 seconds after #38 had already been squash-merged to `master`. The code is stranded on `origin/docs/changelog-and-releasing` (`34c350a`) and never reached `main`. |
| 15 | Before you register summary component (`REGISTRATION-SUMMARY.md`) | DONE | `components/registration-summary/` (v1.4.0, v1.5.1) |
| 16 | Public table from the public shell Tables section (d7, `DATA-TABLE.md`) | DONE | `components/data-table/` (v1.6.0 to v1.9.1); every prop in `DATA-TABLE.md` present |
| 17 | `dist/` committed, CI fails when stale (d9) | DONE | `dist/`; `ci.yml` runs `npm run check:dist` |
| 18 | Semver with a git tag per release (d10) | DONE | Tags `v1.0.0` through `v1.9.1` are present locally and on `origin` (`git ls-remote --tags origin`, 2026-12-02); `v1.9.1` peels to `a7e6b6b`, `v1.8.0` to `3d97dd9`; the later `a14c50b` change is documented separately in `CHANGELOG.md`. |
| 19 | `--127si-*` and `.si-admin-*` kept as aliases (d11) | DONE | `brand/legacy.css` (14 `--127si-` vars); `.si-admin-*` classes in the admin component CSS |
| 20 | Typography: Saira, Maven Pro, Source Sans 3, self-hosted with OFL (ADR 0002) | DONE | `brand/fonts/`, `brand/fonts.css` |
| 21 | Brand System v4 document moves into `brand/` (d15) | DONE | `brand/BRAND-SYSTEM-V4.md` ([#41](https://github.com/Schmidt127/127si-admin-design-system/pull/41)); README and ADR 0002 link here. |
| 22 | Release workflow opens upgrade PRs in consumers (d16) | PARTIAL | `.github/workflows/upgrade-consumers.yml` ([#40](https://github.com/Schmidt127/127si-admin-design-system/pull/40)): dry-run until `CONSUMER_UPGRADE_TOKEN` and `CONSUMER_UPGRADE_LIVE=true`. |
| 23 | Hosted catalogue page (ADR 0001 open item) | NOT STARTED | Catalogue builds to `dist/catalogue/index.html`; no Pages or Vercel config. Needs repo admin. |
| 24 | Baseline UI inventory and script (Phase 0) | DONE | `baseline/INVENTORY.md`, `inventory.json`, `scripts/inventory.mjs` |

### Adoption

**2026-12-02 re-read** of each sibling checkout's `package.json` in the local workspace (each on `main`;
the sibling repos were **not** fetched, so these reflect local checkouts, not necessarily their remotes, and
say nothing about what is deployed):

| Consumer | Pin (prefix) | Version at pin | Behind 1.9.1 |
| --- | --- | --- | --- |
| referee | `a7e6b6b` | 1.9.1 | current |
| bracket | `a7e6b6b` | 1.9.1 | current |
| challenge | `a7e6b6b` | 1.9.1 | current |
| fairfield-basketball-club (`web/`) | `a7e6b6b` | 1.9.1 | current |
| communication | `a7e6b6b` | 1.9.1 | current |
| content | `a7e6b6b` | 1.9.1 | current |
| curriculum | `a7e6b6b` | 1.9.1 | current |
| shared-data | `cf48b9d` | 1.3.3 | 22 commits |
| ranking | *(no dependency)* | — | not adopted |
| tst | *(no dependency)* | — | not adopted |

The 2026-11-23 table below is kept as history; it is superseded by the table above.

**Historical (2026-11-23).** Consumer pins re-read from each platform's `package.json` on **2026-11-23** (full 40-character SHAs).
Library version at each pin from `git show <sha>:package.json`. Distance to **v1.9.1** code pin
`a7e6b6bc5da52ea2641844155b66c23226f81629` via `git rev-list --count <sha>..a7e6b6b`.

Plain-language upgrade guidance: [`CONSUMER-UPGRADE-NOTE.md`](CONSUMER-UPGRADE-NOTE.md).

| Consumer | Package name | Pin (prefix) | Version at pin | Behind 1.9.1 |
| --- | --- | --- | --- | --- |
| referee | `@127si/design-system` | `a7e6b6b` | 1.9.1 | current |
| bracket | `@127si/design-system` | `b0fe48f` | 1.3.4 (`v1.3.4`) | 21 commits |
| challenge | `@127si/design-system` | `b0fe48f` | 1.3.4 | 21 commits |
| fairfield-basketball-club (`web/`) | `@127si/design-system` | `b0fe48f` | 1.3.4 | 21 commits |
| communication | `@127si/design-system` | `b0fe48f` | 1.3.4 | 21 commits |
| content | `@127si/design-system` | `2bf00ce` | 1.0.1 (`v1.0.1`) | 32 commits |
| shared-data | `@127si/design-system` | `cf48b9d` | 1.3.3 | 22 commits |
| curriculum | `@127si/design-system` | `6307af6` | 1.8.1 | 3 commits |
| tst | *(not listed)* | — | — | not adopted |

Risks (updated 2026-12-02):

- **Shared Data is the only adopter still behind** (1.3.3) in the local checkouts. The 2026-11-23 risks
  "most platforms on 1.3.4 or older" and "Content at 1.0.1" are resolved in the local checkouts; whether the
  upgraded pins are deployed was not checked.
- **Tags:** resolved. `v1.4.0`–`v1.9.1` are on `origin` (the 2026-11-23 "tags lag CHANGELOG" risk is
  historical).
- **TST** has no dependency and no `tst` theme in production; palette sign-off is still open (ADR 0001).
- **Enforcement (d14)** per-platform guard tests were not re-audited here.

### Major builds remaining (prioritized)

1. **Form shell background picture (stranded v1.10.0)**: `formBackgroundSrc` exists only on
   `origin/feat/form-shell-background` / `origin/docs/changelog-and-releasing` (PR #39 merged into a stacked
   branch, not `master`). Owner decides whether to re-open it against `main` as v1.10.0 (rebase, rebuild
   `dist/`, CHANGELOG, tag). Until then `FORM-IMAGES.md` promises a slot `main` does not have.
2. **Shared Data pin upgrade to 1.9.1** (the other consumers' local checkouts already pin `a7e6b6b`). See
   [`CONSUMER-UPGRADE-NOTE.md`](CONSUMER-UPGRADE-NOTE.md).
3. **Release automation readiness:** tags through `v1.9.1` are on `origin`. `upgrade-consumers.yml` has never
   run (`gh run list --workflow upgrade-consumers.yml` is empty); the owner-controlled
   `CONSUMER_UPGRADE_TOKEN` / `CONSUMER_UPGRADE_LIVE` settings were not inspected.
4. **Platform guard tests (d14)** in each consumer: hex ratchet, SHA-pin check, no local nav/footer/table.
5. **TST adoption** once the owner rules on its palette.
6. **Hosted catalogue** (needs repository admin for Pages or Vercel).

### Discrepancies (docs versus code)

- `README.md` Layout lists six admin components as examples; the repo ships **17** component folders (see
  Inventory). A fuller list in README is still optional housekeeping.
- `README.md` says components are "plain React and plain CSS"; ADR 0001 d5 allows Tailwind v4 in the
  **build** (`scripts/build.mjs` writes `dist/utilities.css`); runtime components remain framework-agnostic.
- **README lockfile sentence:** an earlier draft of this audit changed README to say `package-lock.json` is
  committed. That was wrong: `.gitignore` excludes it, `git ls-files package-lock.json` is empty, and the
  file in the working tree is an untracked local artifact. README now says again that no lockfile is
  committed (original wording, which was accurate).
- **PR #39 shows MERGED on GitHub but its code is not on `main`** (see item 14).
- `FORM-IMAGES.md` describes separate `background` and `header` assets per form; `RegistrationShell` only
  accepts `formHeroSrc` for the header image.
- `baseline/README.md` adoption table may be stale versus the pins in the table above (re-sync when baseline
  is next updated).
- ADR 0001 open item: TST live colours versus documented Scoreboard palette is still unresolved.

### Branches not merged into `origin/master`

`git branch -r --no-merged origin/master` lists 13 branches. None is in-flight work:

- 10 are squash-merged (no unique patches per `git cherry`): `claude/admin-table-rowheader`,
  `claude/adr-amend-tailwind-shadcn`, `claude/dt-contrast`, `claude/registration-shell-package`,
  `claude/shell-title-logo`, `claude/summary-label-contrast`, `codex/registration-summary-standard`,
  `cursor/datatable-toolbar-wording-5977`, `cursor/revert-pr19-datatable-3734`, `fix/hero-srcset`.
- 3 carry patches not byte-identical to master but appear superseded by later merges (not checked line by
  line): `claude/relaxed-hawking-edybfz` (admin-table v1.8.0, landed as #28 and #32),
  `cursor/data-table-design-review-3734` and `cursor/data-table-youth-participants-6b06` (DataTable, landed
  as #27).

All 13 are candidates for deletion once the owner confirms. Branch deletion was not performed in this audit.

**2026-12-02 update:** `git branch -r --no-merged origin/main` now lists **20**: the 13 above plus 7 newer.
By `git cherry origin/main`: `ci/upgrade-consumers-workflow`, `cursor/changelog-tags-pushed-ddd9`,
`cursor/standardized-agent-skills-1583`, `docs/brand-system-v4-into-brand` have 0 unique patches
(squash-merged); `docs/build-audit-2026-11-17` has 2 (an earlier draft of #37, not checked line by line);
**`feat/form-shell-background` and `docs/changelog-and-releasing` carry the unmerged v1.10.0
background-picture code**. Do not delete those two until the owner decides on v1.10.0.

### Verification performed (2026-12-02)

Re-run in this reconciliation pass (Node 26.13.0, npm 11.20.0, existing `node_modules`, no install):

- `git fetch`; `git status -sb`: `main...origin/main`, 0 ahead / 0 behind; only Markdown docs modified.
- `npm run typecheck`: PASS (exit 0).
- `npm run check:ui-en-dash`: PASS (65 UI files).
- `npm test`: PASS (132 tests, 132 pass, 0 fail).
- `npm run build` / `npm run check` / `npm run check:dist`: **NOT RUN locally.** `node_modules` is missing
  `@tailwindcss/cli` and `tailwindcss` (both pinned `4.3.3` in `devDependencies`); `scripts/build.mjs` line 30
  resolves `@tailwindcss/cli/package.json` and would fail. A build also rewrites tracked `dist/`. An earlier
  session's attempt failed for this reason and restored `dist/` from `HEAD`. This is local dependency state,
  not an observed source defect.
- **CI: verified.** GitHub Actions `CI` run `46964274353` on `main` at `3017910` (2026-12-02): success, every
  step green including `npm install`, `npm run check:dist` (fresh build equals committed `dist/`), typecheck,
  en-dash guard and tests. The 9 runs before it also succeeded. No open PRs.
- `upgrade-consumers.yml`: no runs on record.

### Exact next steps to resume building

See the numbered "Resume here" sequence in
[`status/2026-12-02-repository-reconciliation.md`](status/2026-12-02-repository-reconciliation.md). In short:

1. `npm install` (adds the missing Tailwind dev dependencies locally; lockfile is gitignored), then
   `npm run check` and `npm run check:dist` on a clean tree.
2. Owner decision on the stranded v1.10.0 `formBackgroundSrc` work (PR #39).
3. Shared Data pin upgrade to 1.9.1; confirm the other consumers' pins on their remotes and deployments.
4. Owner decisions: branch cleanup, TST palette, hosted catalogue, consumer guard tests (d14), live mode for
   `upgrade-consumers.yml`.
