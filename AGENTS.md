# pardonned

A static Astro SSG site cataloguing US presidential pardons, deployed to Cloudflare Pages. The scraper pulls clemency data from DOJ warrant notices, writes to a local SQLite file via Drizzle, and the Astro build reads it through a content collection loader.

## Agent skills

### Issue tracker

GitHub Issues at `vidluther/pardonned`, accessed via the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

Canonical state vocabulary: `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`, plus the `new` provenance label and `bug` / `enhancement` categories. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `CONTEXT.md` (domain vocabulary) and `docs/adr/` (ADRs 0001–0006) at the repo root — read the ones touching your area before working. See `docs/agents/domain.md`.

## Code Style

- **Language:** TypeScript (Astro 6, Drizzle ORM).
- **Package manager:** pnpm (Node ≥22.12.0 per `package.json` engines).
- **Linter:** `pnpm lint` → oxlint (config: `.oxlintrc.json`).
- **Formatter:** `pnpm format` → oxfmt (config: `.oxfmtrc.json`).
- **Tests:** `pnpm test` → vitest 4. Tests in `src/lib/__tests__/*.test.ts`. Prefer inline fixtures over DB access (see `## Testing` section below).

## Version Control

- **Tooling:** GitButler (`but` CLI). Bare git also works.
- **Commit messages:** conventional-commits style — `feat:`, `fix:`, `refactor:`, `chore:`, `docs:`, `test:`. Lower-case, imperative mood.
- **Branching:** trunk on `main`. Feature work happens in `.worktrees/<branch-name>/` (see `## Gotchas` note), merged via GitHub PR.
- **CI:** `.github/workflows/ci.yml` runs lint + format check + tests on PRs and pushes to `main`. `.github/workflows/build-and-deploy.yml` runs scrape + build + deploy on a daily schedule (06:00 UTC) and manual dispatch.

## Commands

```bash
pnpm dev             # Astro dev server
pnpm build           # Production build (requires data/pardonned.db)
pnpm test            # vitest (not jest)
pnpm lint            # oxlint
pnpm format          # oxfmt
pnpm format:check    # oxfmt --check (what CI runs)
pnpm scrape          # All presidents, ~5-10 min via Playwright
pnpm scrape:trump2   # Single-president variants: trump2 | biden | trump1 | obama | bush | clinton
```

## Data flow

```
DOJ warrants  →  src/scraper/scrape.ts  →  data/pardonned.db  (SQLite + Drizzle)
                                                  ↓
                                 src/loaders/pardon-details.ts  (content collection loader)
                                                  ↓
                                       src/content.config.ts
                                                  ↓
                        src/pages/*.astro  (read via getCollection("pardonDetails"))
                                                  ↓
                                               dist/
                                                  ↓
                       GitHub Actions → Cloudflare Pages (daily cron + manual dispatch)
```

The loader joins `pardons` against `administrations` and exposes `administration_slug`, `president_name`, and `term_number` on every entry — consumers never hit the DB directly during build.

## Key files

- `src/db/schema.ts` — Drizzle schema for `administrations` and `pardons` tables
- `src/loaders/pardon-details.ts` — content collection loader (SQLite query + join)
- `src/content.config.ts` — Astro content collection config
- `src/lib/pardon-clause.ts` — clause predicates for `offense`/`district`/`original_sentence`; every surface rendering these fields must go through it (ADR-0006)
- `src/lib/pardon-stats.ts` — `computeStats`, `filterByAdministration`, etc.
- `src/lib/president-names.ts` — display-name formatter + collection index builder
- `src/lib/slugify.ts` — URL slug generator (checks override map, caps at 60 chars with sha1 suffix fallback)
- `src/lib/pardon-slug-overrides.ts` — manual slug overrides for long `recipient_name` values
- `src/scraper/scrape.ts` — scraper entry point
- `.github/workflows/build-and-deploy.yml` — CI: scrape → build → Cloudflare deploy
- `.github/workflows/ci.yml` — CI: lint → format check → tests (PRs + main)

## Database

`data/pardonned.db` is gitignored but required for builds. Bootstrap options:

```bash
pnpm scrape              # Repopulate from DOJ sources (slow, 5-10 min)
# or copy data/pardonned.db from another checkout
# or symlink from a sibling worktree: ln -sf ../../data data
```

## Testing

- vitest 4, not jest. Tests live in `src/lib/__tests__/*.test.ts`.
- Prefer **inline fixtures over DB access** — see `src/lib/__tests__/president-names.test.ts` and `src/lib/__tests__/slugify.test.ts` for the convention (plain JS objects shaped like collection entries, no loader calls).

## PR reviews

Automated code review is handled by ChatGPT — don't run a separate review pass or post comments, reviews, or approvals unless asked.

Before opening a PR, and when addressing review feedback, verify:

- **Gates:** `pnpm lint`, `pnpm format:check`, `pnpm test` — the same checks CI runs. Tests must use inline fixtures, never `data/pardonned.db`.
- **Pardon clauses (ADR-0006):** any diff rendering `offense`, `district`, or `original_sentence` must go through the predicates in `src/lib/pardon-clause.ts`. Raw rendering states a false conviction for preemptive pardons.
- **Names:** comparisons against `recipient_name` must normalize U+00A0 (NBSP) first. New long names need an entry in `src/lib/pardon-slug-overrides.ts` (else the OG-image build step dies with `ENAMETOOLONG`), and slug collisions silently collapse detail pages.
- **Data flow:** pages read through the content collection loader, never the DB directly. Scraper sentinels (`"N/A"`, `"Download PDF Clemency Warrant"`) must not reach display fields.
- **Domain:** read the ADRs in `docs/adr/` touching the diff and check vocabulary against `CONTEXT.md`.

## Gotchas

- **Never render `offense`, `district`, or `original_sentence` raw**: ~6 records are preemptive pardons (no conviction — Fauci, Milley, Tina Peters, Hunter Biden, two group clemencies) whose fields carry scope legalese or scraper sentinels (`"N/A"`, `"Download PDF Clemency Warrant"`). Rendering them raw states a false conviction. Always go through the predicates in `src/lib/pardon-clause.ts` — see ADR-0006 and CONTEXT.md ("Preemptive pardon"). Related: em-dash in the detail-page aside means _unknown_; _inapplicable_ values (scope-mode records) omit the row entirely.
- **U+00A0 non-breaking spaces in `recipient_name`**: scraped from `&nbsp;` in DOJ HTML. ~14 pardon records carry NBSPs somewhere in the name (e.g. "Robin Marie Davis", "Terrance Cox", the Biden family group pardon). Any string comparison against `recipient_name` must account for this — three records have slug-override keys using `\u00A0` explicitly in `src/lib/pardon-slug-overrides.ts`, and the /search name matcher normalizes NBSPs before comparing (`normalizeName` in `src/pages/search.astro`).
- **Long `recipient_name` values need manual slug overrides**: ~21 records have names >50 chars, including one 374-char group clemency (the January 6 Select Committee). If the scraper discovers a new long name, `pnpm build` crashes with `ENAMETOOLONG` on the OG image step — add the new record to `src/lib/pardon-slug-overrides.ts`.
- **Slug collisions cause ~30 pardons to collapse**: `getStaticPaths` deduplicates on the slug param, so two different pardons with the same slugified name produce only one HTML page. Pre-existing issue tracked in #13; don't be surprised when `2149 rows read` produces only `2119 pages built`.
- **`.worktrees/` is the isolated-work convention**: feature work happens in `.worktrees/<branch-name>/` project-local worktrees. Gitignored. Create with `git worktree add .worktrees/<name> -b feature/<name>` and symlink `data/` before building.
- **Home page hero is hardcoded**: `src/pages/index.astro:100` says "Pardons granted by Donald J Trump" regardless of which administration's data is displayed. Interim state until #7 lands.

## Deploy

`.github/workflows/build-and-deploy.yml` runs on a daily schedule (06:00 UTC) and via manual workflow dispatch: runs the scraper, builds the site, uploads `dist/` to Cloudflare Pages via wrangler. Required GitHub Actions secrets:

- `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`
- `PUBLIC_POSTHOG_PROJECT_TOKEN`, `PUBLIC_POSTHOG_HOST` (baked into HTML at build time, so they must be set as secrets not runtime env)
