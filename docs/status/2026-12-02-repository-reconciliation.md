# Repository reconciliation: 2026-12-02

Docs-versus-code reconciliation of `127si-admin-design-system` (npm package `@127si/design-system`).
Only Markdown docs were changed. Running status lives in [`../BUILD-STATUS.md`](../BUILD-STATUS.md).

| Field | Value |
| --- | --- |
| Audit date | 2026-12-02 |
| Branch | `main` (tracks `origin/main`; `origin/HEAD` -> `origin/master`, same commit) |
| Commit | `30179106b78c7aeb32bb684aeac12205b0eb13a5` ("docs: add agent skills and release runbook for AI assistants (#43)") |
| Remote sync | after `git fetch`: 0 ahead / 0 behind `origin/main` |
| Working tree | Modified, uncommitted: `README.md`, `docs/BUILD-STATUS.md`, `docs/CONSUMER-UPGRADE-NOTE.md` (started by an earlier session, corrected here), plus this new file. No source, `dist/`, workflow or package changes. |
| Package version | `1.9.1` (`package.json`); latest tag `v1.9.1` -> `a7e6b6b` |

There is no deployment config (no `vercel.json`, Netlify, Dockerfile), no migrations, and no env example
files in this repository. It ships as a Git-pinned npm package; "deployment" means consumers pinning a SHA.

## Implemented

- 17 component folders, each with component, CSS, `RULES.md` and a test; all exported from `index.ts` and
  shown in the catalogue (`BUILD-STATUS.md` items 1-13, 15-17, 19-21, 24).
- Brand tokens, TST theme, legacy aliases, self-hosted fonts, Brand System v4 in `brand/`.
- Committed `dist/` with a CI freshness check (`npm run check:dist`).
- Tags `v1.0.0`-`v1.9.1` on `origin`; `CHANGELOG.md` and `docs/RELEASING.md`.
- `upgrade-consumers.yml` workflow (dry-run by default).

## Tested & verified

- Locally, 2026-12-02: `npm run typecheck` PASS; `npm run check:ui-en-dash` PASS (65 files); `npm test` PASS
  (132/132).
- CI: GitHub Actions run `46964274353` on `main` at `3017910`, success on every step (npm install,
  check:dist, typecheck, en-dash, tests). Previous 9 runs also succeeded.
- Remote tags verified with `git ls-remote --tags origin`.

## Historical-only claims

- Earlier session (same day): `npm run check` blocked because `@tailwindcss/cli` was missing; `dist/`
  restored from `HEAD`. Consistent with what this pass found in `node_modules`.
- 2026-11-23 audit (`git show a9006d1:docs/BUILD-STATUS.md`): consumer pins at 1.3.4 / 1.0.1 etc. Superseded
  by the 2026-12-02 local re-read below.
- Branch analysis of the original 13 unmerged branches (2026-11-23), not re-checked line by line.

## Incomplete

- **Form shell background picture:** `RegistrationShell` on `main` has only `formHeroSrc`.
  `formBackgroundSrc` (v1.10.0, commit `8768665`) was written and PR #39 shows MERGED, but it merged into
  the stacked branch `docs/changelog-and-releasing` 3 seconds after #38 had been squash-merged to `master`.
  The code is stranded on `origin/docs/changelog-and-releasing` (`34c350a`) and
  `origin/feat/form-shell-background`.
- Release automation (`BUILD-STATUS.md` item 22): workflow exists, never run, live mode off.
- Hosted catalogue (item 23): not started.
- Shared Data still pins 1.3.3.

## Blocked

- Local `npm run build` / `npm run check` / `npm run check:dist`: `node_modules` lacks `@tailwindcss/cli`
  and `tailwindcss` (4.3.3). Needs `npm install` (lockfile is gitignored, so this changes no tracked file).
  Not run here because the task forbade installs and the build rewrites tracked `dist/`.

## Production-owner action

- Decide the fate of the stranded v1.10.0 background-picture work (re-open against `main`, or drop it).
  `FORM-IMAGES.md` now describes `main` as it is and marks this as pending (see Follow-up fixes).
- Approve deletion of stale remote branches (20 unmerged by name; 2 hold the v1.10.0 code, keep those
  until the decision above).
- `CONSUMER_UPGRADE_TOKEN` / `CONSUMER_UPGRADE_LIVE` for live upgrade PRs (not inspected).
- TST palette sign-off (ADR 0001 open item); hosted catalogue needs repository admin.

## Follow-up fixes (2026-12-02)

Later the same day, on branch `docs/stale-doc-fixes-2026-12-02`, the stale secondary docs this audit found
were corrected (Markdown only):

- `docs/FORM-IMAGES.md`: now says `RegistrationShell` on `main` (v1.9.1) takes only the header picture
  (`formHeroSrc`) and has no background slot; the unmerged v1.10.0 `formBackgroundSrc` work (PR #39) is
  marked pending an owner decision. The 2026-11-11 platform status is kept as history, with a 2026-12-02
  status for Challenge and Referee read from their `origin/main`.
- `baseline/README.md`: new dated "Consumer pins, 2026-12-02" table read from each sibling's `origin/main`
  after `git fetch` (not just local checkouts). Result: the 7 adopters other than Shared Data pin
  `a7e6b6b` (1.9.1) on their remotes; Shared Data pins `cf48b9d` (1.3.3); Ranking and TST have no
  dependency. The 2026-11-11 reading notes are kept as history; generated `INVENTORY.md` was not edited.
- `README.md` Layout: lists all 17 component folders (plus internal `_shared/`), matching `components/`,
  `index.ts` and the catalogue.

Still open: whether consumers' deployed builds run 1.9.1 (remotes now confirmed, deployments not).

## Needs deployment / migration / integration / browser verification

- Whether consumers' deployed apps run 1.9.1 (only local sibling `package.json` files were read).
- Visual check of the v1.8.0 `AdminTable` restyle in each consumer.
- Consumer guard tests (ADR 0001 d14) were not audited.
- Catalogue page in a browser (`dist/catalogue/index.html`) was not opened in this pass; axe runs in tests.

## Verification table

| Item | Verified locally | Verified in CI | Verified in production | Reported historically (not reverified) | Unknown/blocked |
| --- | --- | --- | --- | --- | --- |
| Typecheck | Yes (PASS) | Yes (run 46964274353) | n/a | | |
| UI en-dash guard | Yes (65 files) | Yes | n/a | | |
| Unit/render/axe tests | Yes (132/132) | Yes | n/a | | |
| Build / `dist/` fresh | No | Yes (`check:dist`) | n/a | Earlier session: local build failed (missing Tailwind CLI) | Local: blocked on `npm install` |
| Tags v1.0.0-v1.9.1 on origin | Yes (`ls-remote`) | n/a | n/a | | |
| v1.10.0 background slot on `main` | No (absent) | n/a | n/a | PR #39 "merged" | |
| Consumer pins at 1.9.1 | Local sibling checkouts only (7 of 8 adopters) | No | No | 2026-11-23 table | Remote/deployed pins unknown |
| `upgrade-consumers.yml` | Config read | Never run | n/a | | Secrets/variables not inspected |
| Hosted catalogue | n/a | n/a | No | | Not started |
| Consumer guard tests (d14) | No | No | No | | Unknown |

## Remaining work

**Local development**
- `npm install` to restore `@tailwindcss/cli` and `tailwindcss`.

**Tests/build**
- `npm run check` and `npm run check:dist` locally on a clean tree after install.

**Deployment**
- Shared Data pin upgrade to `a7e6b6b` (1.9.1) in that repo, with its lockfile.
- If v1.10.0 is revived: rebase onto `main`, rebuild `dist/`, CHANGELOG, tag, then consumer pin PRs.

**Production configuration**
- `CONSUMER_UPGRADE_TOKEN` / `CONSUMER_UPGRADE_LIVE` (keep live mode off until decided).
- Hosted catalogue (Pages or Vercel), needs repo admin.

**Owner approval**
- v1.10.0 decision; branch cleanup; TST palette; enabling live upgrade automation.

**Integration/E2E**
- Confirm consumer pins on their remotes and in deployed builds; visual QA of AdminTable after upgrades;
  audit consumer guard tests.

## Resume here

1. `cd C:\Users\mschmidt_fairfield\Documents\GitHub\127si-admin-design-system`
2. `git fetch && git status -sb` (expect `main...origin/main`, only doc changes until they are committed)
3. Review and commit the doc changes on a branch (owner choice): `git switch -c docs/reconciliation-2026-12-02`
4. `npm install`
5. `npm run check`
6. `npm run check:dist` (must leave `git status --porcelain -- dist` empty)
7. `gh run list --limit 5` (confirm CI still green)
8. `git log --oneline origin/main..origin/docs/changelog-and-releasing` and `gh pr view 39` to brief the
   owner on the stranded v1.10.0 work
9. In `127si-shared-data`: `git fetch && git grep -n "127si/design-system" -- package.json`, then prepare the
   1.9.1 pin upgrade per [`../CONSUMER-UPGRADE-NOTE.md`](../CONSUMER-UPGRADE-NOTE.md)
10. For each other consumer: `git -C ../<repo> fetch && git -C ../<repo> show origin/main:package.json` to
    confirm the `a7e6b6b` pin is on its remote
