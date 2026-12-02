# Baseline

`INVENTORY.md` and `inventory.json` record what each platform's UI looked like in code when the shared design
system work started (2026-11-11). They are generated; do not edit them by hand.

```sh
# fetch origin/main in each sibling checkout first, then:
node scripts/inventory.mjs --root .. --ref origin/main --out baseline
```

The script only runs read-only git commands against the ref, so it is safe to run next to checkouts that have
other work in progress.

## Consumer pins, 2026-12-02

The "Design system pin" column in `INVENTORY.md` is the 2026-11-11 baseline and is generated, so it is not
edited here. Current pins, read on 2026-12-02 from each sibling repository's `origin/main` after
`git fetch` (`package.json`; `web/package.json` for the marketing hub). This is what is on GitHub, not what is
deployed.

| Consumer | `origin/main` commit | Pin (prefix) | Version at pin | Behind 1.9.1 |
| --- | --- | --- | --- | --- |
| bracket | `e5dc831` | `a7e6b6b` | 1.9.1 | current |
| challenge | `dd4564ce` | `a7e6b6b` | 1.9.1 | current |
| communication | `8f2f4af` | `a7e6b6b` | 1.9.1 | current |
| content | `d7e92de` | `a7e6b6b` | 1.9.1 | current |
| curriculum | `404d08e` | `a7e6b6b` | 1.9.1 | current |
| fairfield-basketball-club (`web/`) | `5627314` | `a7e6b6b` | 1.9.1 | current |
| referee | `72d3d60` | `a7e6b6b` | 1.9.1 | current |
| shared-data | `b114215` | `cf48b9d` | 1.3.3 | 22 commits |
| ranking | `1fc577d` | *(no dependency)* | - | not adopted |
| tst | `fc767cf` | *(no dependency)* | - | not adopted |

Every pin is a full 40-character SHA (`github:Schmidt127/127si-admin-design-system#<sha>`); none pins a branch.
Version at pin is from `git show <sha>:package.json` in this repository; distance is
`git rev-list --count <sha>..a7e6b6b`. Unlike the 2026-11-11 run, Bracket fetched normally and the marketing
hub is now cloned next to the other repositories. The notes below are kept as history of the 2026-11-11 run.

## Reading notes for the 2026-11-11 run

- Seven repositories were fetched on 2026-11-11 before the run. **Bracket was not fetched**: the agent account
  (`MikeSchmidtAgent`) has no access to `Schmidt127/127si-bracket-platform`, so its row is the local
  `origin/main` ref as last fetched by the owner (commit dated 2026-11-09) and may be behind GitHub.
- The marketing hub `127si-fairfield-basketball-club` is not cloned on the workstation and the agent account
  cannot read it; it is not in the inventory.
- Counts are by pattern match and indicate scale. Hex literals in TS/JSX are counted only when quoted. "Local
  shell and pattern files" is a file-name match, not proof that a file is in use.
- Findings that differ from the 2026-11-11 audit of stale checkouts:
  - Content and Shared Data already pin the package by full SHA. Only Referee still pins `#master`.
  - Content already has CI (`ci.yml`, `production-smoke.yml`).
  - Shared Data tracks both lockfiles; its CI runs `npm ci` and fails on `main` because `package-lock.json`
    still records Next 15.5.29 while `package.json` and `pnpm-lock.yaml` say 16.4.5.
  - Team Shot Tracker's live token values on `main` are not the documented Scoreboard palette: `--sb-black` is
    `#18181b`, `--sb-amber` is `#06b6d4` (cyan) and `--tst-alert` is `#10b981`, since TST PR #129 (2026-11-09).
    `docs/BRAND.md` and `decisions.md` in that repo still say black `#121417`, amber `#FFB000`, red `#D62839`.
    The owner must say which is intended before TST adopts the shared theme.

The guard tests added in the enforcement phase ratchet from these numbers: a count may go down, never up.
