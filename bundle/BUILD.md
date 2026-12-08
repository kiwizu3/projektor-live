# bundle/ — locally built Projektor bundle (v0.11.4-custom.11)

This directory holds a Projektor build made **from source** on a local machine,
instead of the upstream release artifact. It exists because the deployed app
carries local changes that are not in any upstream release:

- Assignee field on the "New issue" form (assignee at creation)
- Project tabs scoped to the current project (`?project=` / `?projectId=`)
- Sidebar "All Projects" (`/issues`, unfiltered)
- Project colours (nullable `color` column + picker + tinted badges/refs)
- Delete button on the issue detail page (next to Share; confirm, then back to
  the project's issues) — the backend `DELETE /api/issues/:id` already existed
- Sprint assignment on issues (detail-page Sprint selector + New issue form
  field; `sprintId` on create/update, validated against the issue's project)
- Project colour picker moved into a project settings modal (Settings button
  in the project header; the only place to set a colour)
- Sidebar Settings button → `/settings/resources`: live Cloudflare resource
  limits (D1, KV, R2, Workers, Durable Objects, Access) with Free-plan limits
  as of December 2026 and measured usage where the Worker can see it, via the
  new read-only `GET /api/admin/resource-limits` (admin-only)
- Defect fixes from v11 browser verification (custom.3):
  - Delete uses an in-app confirm dialog (shared `Dialog`) instead of
    `window.confirm`, which native dialogs in the verification shell made
    invisible and which blocked the main thread; Cancel leaves the issue
    untouched, Confirm deletes and returns to the project's issues
  - DELETE retries once after 200 ms on a transient fetch failure
    (`ApiOfflineError` on first attempt, retry then succeeding); only DELETE
    is retried — the retry is scoped to DELETE at the call site so the extra
    await tick cannot disturb the shared GET path's dedupe timing
  - Project settings colour picker: the selected swatch now shows a
    checkmark as well as the ring, and None has a visible selected state, so
    a project with no colour set can no longer be misread as Purple
  - Resource limits D1 card: honest "not visible from inside the Worker"
    note when no size is measured (D1 exposes schema PRAGMAs only, no
    storage size), instead of implying a limit figure is a measurement
- Comfortable spacing pass (custom.4): the default density grew one step —
  `--space-unit` 0.5→0.625rem, `--row-py` 0.5→0.625rem, `--control-height`
  2.25→2.5rem, `--topbar-height` 56→60px, plus roomier sidebar gutters,
  buttons/selects (36px, 32px small) and menus. Same layout, colours,
  Poppins/GAMES branding and hierarchy; the compact density variant is
  unchanged as the deliberate dense opt-in. Pinned by
  `tokens.spacing.test.ts`; the tap-target standard moved to 36px/32px.
- Multiple assignees per issue (custom.4): `issue_assignees` join table
  (migration 0084, backfilled from every existing `assignee_id` at position
  0); `issues.assignee_id` stays as the first assignee, kept in sync by the
  service on every write, so single-assignee reads keep working. API accepts
  `assigneeIds` (max 20, each a workspace member, validated in one chunked
  query) on create/update alongside the legacy `assigneeId` (assigneeIds
  governs when both are present); `assignee=me` matches any assignee;
  serializers return the `assignees` array on list/get/batch; MCP create/
  update tools take `assigneeIds` the same way. The web Assignee field is a
  multi-select (checkbox/tag style) in the New issue form and the issue
  detail sidebar; list rows, backlog rows and board cards show the first
  name + `+N` with the full set in the tooltip. Deleting an issue, project
  or workspace removes its join rows explicitly (never relying on the FK
  cascade).
- Text icons replaced with Heroicons, app-wide (custom.5): `@heroicons/react`
  added as a dependency; every text glyph used as an icon (carets, sort
  arrows, back/forward arrows, close `×`, plus `+`, disclosure `▸`,
  checkmarks, emoji/info marks) is now a Heroicons outline icon, and the
  existing inline Feather SVGs were swapped for their Heroicons equivalents
  so the set is consistent. All text labels are unchanged, as are layout,
  colours, fonts, spacing and behaviour. The app is Preact, so Heroicons
  (React components) render via the `preact({ compat: true })` alias;
  `apps/web/src/test/heroicons.test.tsx` pins that setup. `Base.astro`
  (server-rendered, not an island) inlines the Heroicons SVG path data
  directly instead of components. One build consequence: `@heroicons/react`
  must be bundled, not external, in the SSR/prerender build — left external,
  Node resolves its `react` import to real React and prerender fails with
  "[object Object] is not a valid HTML tag name". `apps/web/astro.config.mjs`
  now has a `configEnvironment` hook (`heroiconsSsrPlugin`) that adds
  `@heroicons/react` (plus `react`/`react-dom`) to `noExternal` for the
  `ssr` and `prerender` environments. Top-level `vite.ssr.noExternal` does
  not reach the prerender environment and is not used.
- Double checkmark in the Assignees multi-select fixed (custom.5): each
  selected row showed two checks — a CSS `::after` "✓" at the right edge
  plus an inline "✓" at the left. The CSS rule is removed; the row now
  renders exactly one `CheckIcon` in the left check slot (single-select
  `Select.tsx` got the same treatment so it keeps its marker). Pinned by
  the check-count assertions in `MultiSelect.test.tsx` / `Select.test.tsx`.
- Renamed display name survives re-login (custom.5, code only — no user
  renamed in this build): `upsertUserByEmail` computed
  `name = email.split("@")[0]` and ran `ON CONFLICT(email) DO UPDATE SET
  name = excluded.name`, so every login after the caches expired overwrote a
  renamed display name with the email prefix. The conflict handling is now
  `ON CONFLICT(email) DO NOTHING` (same fix in the dev `/bootstrap`
  endpoint, which had a second copy); new users still default to the
  email-prefix name. Pinned by the "renamed display name survives re-login"
  test in `apps/api/src/test/auth.test.ts` (verified it fails without the
  fix).
- Full-dashboard restyle + rename to Cadence (custom.6): the whole web app
  now matches Kavinda's reference dashboard — soft white cards with large
  rounded corners (~16–20px) on a dotted light background, dark + yellow
  accent cards, green/orange/blue accents, striped progress bars,
  pills/chips, circular chevron buttons, Inter type. `tokens.css` carries
  the new scale (Inter font stack; radii sm 8 / md 12 / lg 16 / sheet
  20px; light bg `#f5f5f3`, surface `#ffffff`; sky accent `#0369a1` light /
  `#38bdf8` dark; note `#fde68a`/`#fbbf24`; dark-card `#111214` etc.) and
  `global.css` maps them into the Tailwind theme; `shell.css` adds the
  dotted body background and the dark-pill active nav; `components.css`
  adds `.card`, `.card-dark`, `.note-card`, `.pill`, `.bar-striped`,
  `.chevron-btn`. Pinned by `tokens.restyle.test.ts`. The comfortable
  spacing from custom.4 is unchanged, as are project colours and
  status/priority semantics; dark theme stays usable and coherent.
- Poppins dropped entirely (custom.6, Kavinda's call): Inter is the UI
  face everywhere, self-hosted (`apps/web/public/fonts/Inter-Variable.woff2`
  + `@font-face` in `Base.astro`; IBM Plex Sans font files deleted).
  `scripts/patch-web-ui.py` no longer injects any font — it is logo-only
  now and fails the build if the string "Poppins" shows up anywhere in the
  bundle. No "Poppins" in the built `web/` (verified).
- Product renamed to Cadence (custom.6): the topbar wordmark, all page
  titles/meta (`— Cadence`), the manifest name/short_name, the deploy-level
  brand default (`apps/api/src/routes/config.ts`, `utils/brand.ts`
  `DEFAULT_NAME`, mark fallback "P"→"C"), the share view's "Go to Cadence",
  and the workspace name in prod D1 (done directly in D1, slug stays
  `projektor`). The Worker, GitHub repo, D1/KV/R2 names and the GAMES logo
  are unchanged; the URL stays `projektor.kiwiyaaa.workers.dev`. The
  only remaining "Projektor" strings in the built HTML are the `Projektor
  Mono` monospace font name. Test fixtures that asserted the old deploy
  default were updated (`brand.test.ts`, `ShareView.test.tsx`,
  `Base.pwa-register.test.ts`, `WikiPage.test.tsx`,
  `apps/api/src/test/config.test.ts`).
- Island accents (custom.6): the metrics lead-time Count tile is the dark
  featured card (`StatTile tone="dark"` / `DistributionTiles featured`);
  the sprint velocity bars use the striped track (`.bar-striped`); the
  active-sprint notice is the yellow note card (`.note-card`).
- All Projects header no longer leaks the last project (custom.7, Kavinda's
  report Dec 7 evening): on a global list page with no project param in the
  URL (`/issues`, `/wiki`, `/sprints`, `/epics`, `/metrics`, `/feedback`),
  `ProjectNav` now renders an "All Projects" header (no project badge, links
  to the projects list) and unscoped tabs — Overview `/`, Issues `/issues`,
  Wiki `/wiki?scope=workspace` (the workspace-wide wiki), Sprints `/sprints`,
  Epics `/epics`, Metrics `/metrics`, Feedback `/feedback` — instead of
  backfilling the header/tabs from the last-visited or first project (Atlas)
  via the shared store's `matchProjectId` fallback. Detail pages (a feedback
  source, an issue, a wiki page, a project overview) keep the old resolution.
  Scoped pages are unchanged: with a project param the header and tabs stay
  scoped to that project exactly as before. Caveat, by design: Sprints,
  Epics, Metrics and Feedback have no workspace-wide view — their pages
  resolve a project on their own — so their bare tab links land on pages
  that still show one project's content; only Issues and Wiki are genuinely
  global in the All Projects view.
- Genuine workspace-wide views for Sprints, Epics, Metrics and Feedback
  (custom.8, closing the custom.7 caveat above): opening any of the four
  with no project hint in the URL (the All Projects context) now lists
  content across every visible project and never silently falls back to one
  project — the shared store fallback (`matchProjectId`, last-visited then
  first project) is untouched and still governs every island's scoped
  cold-start; global mode is explicit (no URL hint = global) and simply
  never calls it. Sprints list via `GET /api/sprints` (no `projectId`;
  `ListSprintsSchema.projectId` optional, visibility-filtered per project)
  grouped under project headings, with a project picker on the create form
  and a count-aware active-sprint notice; Epics list via the issues list
  with no `project` param and gain a Project column (table + mobile card),
  the create modal's picker already covered multi-project; Metrics fetch
  `GET /api/flow-metrics` (new workspace op; same aggregate shape, same
  window) and hide the per-project Code hotspots section in global mode;
  Feedback lists via `GET /api/feedback-sources` (new workspace op, with
  `projectId`/`projectName`/`totalCount`/`lastSeenAt` per source) grouped
  under project headings, with a project picker in the New source modal.
  Scoped mode is byte-for-byte the old behaviour on all four pages, and
  `GET /api/flow-metrics` needed an auth line in `index.ts` (the same
  two-line precedent as `/api/tool-usage`) — without it the route 500'd
  with no user on the context. Pinned by API tests for all three new
  endpoints (owner-aggregates + member-visibility + MCP/REST parity for
  flow metrics; project labels/totals/last-seen + admin gate for feedback
  sources; cross-project + member-visibility for sprints) and by
  global/scoped web tests on all four islands.
- Sort by project (custom.9, Kavinda's request Dec 7 evening): the issues
  Sort menu gains a "Project" option (right after Created). `sortIssues`
  treats it as a composite sort: project order is always A–Z by project
  name (falling back to the project key, then ""), so one project's tasks
  sit together, and the direction toggle only flips the Created order
  inside each project (default desc = newest first, matching the Created
  default) — flipping the project order with the toggle would scatter the
  groups Z–A. Because the list and the board both render the same
  client-sorted array (board columns filter it, preserving order), the one
  comparator covers both: list rows group by project, and board cards sit
  together inside each status column (columns stay status-based). The
  option stays available in a single-project view, where it is a harmless
  no-op (all rows share one project, so the order falls through to
  Created). Pinned by `sortIssues — project` tests in
  `board-utils.test.ts` (grouping + within-project Created + direction
  flip + board-column contiguity + default sort unchanged + name/key
  fallback).
- Issue detail back button no longer lands on the wrong project
  (custom.10, Kavinda's report Dec 7 night): `useBackHref` in
  `IssueDetail.tsx` used to require a query string on the referrer, so the
  bare All Projects list (`/issues`, no query) was rejected as a referrer
  and the "← Issues" breadcrumb fell back to the issue's own project list
  (`/issues?project=VODAFONE` for a Vodafone issue) — opening an issue
  from All Projects and going back landed on that project instead of All
  Projects, while scoped lists (which carry `?project=…`) worked, so it
  only showed up sometimes. The referrer is now accepted when it is a
  same-origin list page (`/issues` or `/epics`, with or without a query);
  `/issues/view` (the detail route itself) and cross-origin referrers are
  not list referrers and fall through to the issue's own project list —
  the only target the issue itself determines, never last-visited state.
  The post-delete redirect shares the same `backHref`, so it is fixed by
  the same change. Pinned by 6 new tests in `IssueDetail.test.tsx`
  (bare All Projects referrer, scoped referrer, no referrer, detail-page
  referrer, cross-origin referrer, bare `/epics` referrer); the bare
  All Projects test was verified to fail on the old code.
- Issue detail header shows the issue's own project, never the sticky
  last-visited one (custom.11, Kavinda's approval Dec 8, closing the
  custom.10 adjacent item). Correction to that item's premise, found while
  implementing it: `ProjectNav` was never rendered on the issue detail
  pages at all — so no wrong project could have shown there; the header
  is added by this change (both entry points: `pages/issues/view.astro`,
  which also serves the pretty URLs via the Worker's fallback, and the
  dev-only pretty route). `ProjectNav` now derives its hint from the
  pretty path key (`/projects/<KEY>/issues/<N>/…`, path hints take
  precedence over query hints), and on the issue detail route `?id=` is
  the *issue* id, never a project hint. On `/issues/view?id=…` the URL
  carries no key until the issue loads and canonicalises the address bar,
  so the nav renders nothing and does not resolve there — the issue
  publishes its own project (id/key/name; no slug/colour) to the shared
  `currentProject` signal once loaded, and the nav upgrades to the full
  summary once the canonical URL gives it the path key. A resolved
  project that contradicts the URL hint is stale (carried over by
  client-side navigation) and is never rendered; the effect re-resolves
  the hinted one. The feedback source detail page (`/feedback/<id>`)
  keeps the old fallback — its path carries no project key — and the
  test that pinned it is re-scoped to say so. No pageLabel on the issue
  page: IssueDetail sets the tab title to `<ref> - <title>` itself.
  Pinned by 3 new tests in `ProjectNav.test.tsx` (path-key resolution
  with the last-visited project seeded to another project, stale-project
  guard, `/issues/view?id=…` pending state — all three verified to fail
  on the old `ProjectNav`) and 3 in `IssueDetail.test.tsx` (publish sets
  the shared project, publish replaces a stale different project,
  publish never overwrites a full summary for the same project).

## How it was produced

Source: `TAJD/projektor` at v0.11.4, plus the local changes in
`../patches/source-changes.patch` (applied as working-tree edits in the source
checkout; the source repo has no remote to push them to, so the patch file is
the record — re-apply it to a clean v0.11.4 checkout to reproduce).

Build (from the source repo root):

```bash
PUBLIC_WORKSPACE_SLUG=projektor bash scripts/build-release.sh v0.11.4-custom.11
```

That runs `pnpm --filter @projektor/web build` and the API dry-run bundle, and
stages `worker.js`, `web/`, `migrations/` under `dist/release-stage/`. Those
three were copied here verbatim. (`pnpm` 10.18.0 is at
`~/workspace/tools/pnpm/node_modules/.bin/pnpm`, not on PATH — prefix the
build with `PATH="$HOME/workspace/tools/pnpm/node_modules/.bin:$PATH"` and
`npm_config_manage_package_manager_versions=false`.)

- Tests at build time (custom.8): web 94 files, 1137 tests, all passed
  (exit 0) — the first full run showed 8 failures, all in files this change
  does not touch and all explained: 6 in `src/test/font-subset.test.ts`
  plus 1 in `IssueDetailParts.test.tsx` failed only because that run was
  invoked from the repo root (`--root apps/web`), which breaks the tests'
  cwd-relative font paths; re-run from `apps/web` they pass, and 1 in
  `utils/markdown.test.ts` ("serialises overlapping renders", the same
  5 ms timing race noted at custom.7, untouched by this change) passes
  standalone and in the clean re-run. API 134 files, 2423 tests, all passed
  (exit 0). `pnpm lint` (biome) green across 565 files. Production build
  green; `bundle-budget` green with no update
  (initial 197.88 KiB gzip, +1.29 KiB from the four global views; lazy
  1090.40 KiB, worker 412.08 KiB). `astro check` still cannot
  run on this VM (OOM, see the custom.6 note); bare `tsc --noEmit` on the
  web tsconfig again reports only the 13 pre-existing `packages/types`
  errors and zero errors in web source. `gen:docs` run, idempotent on
  re-run (new `get_workspace_flow_metrics`, `list_workspace_feedback_sources`
  and workspace `list_sprints` ops in the catalog/OpenAPI).
- Tests at build time (custom.9): web 94 files, 1143 tests, all passed
  (exit 0) — first full run green, including the 6 new `sortIssues —
  project` tests. API 134 files, 2423 tests, all passed (exit 0). `pnpm
  lint` (biome) green across 565 files (one `biome check --write` format
  fix in the new test block). Production build green; `bundle-budget`
  green with no update (initial 197.95 KiB gzip, +0.07 KiB from the sort
  option; lazy 1090.40 KiB, worker 412.08 KiB). `astro check` still cannot
  run on this VM (OOM, see the custom.6 note); bare `tsc --noEmit` on the
  web tsconfig again reports only the 13 pre-existing `packages/types`
  errors and zero errors in web source. `gen:docs` not run — no
  operations, schemas, or docs touched.
- Tests at build time (custom.10): web 94 files, 1149 tests, all passed
  (exit 0) — first full run green, including the 6 new back-button-target
  tests in `IssueDetail.test.tsx`; the bare-All-Projects-referrer test
  was verified to fail on the old `useBackHref`. API 134 files, 2423
  tests, all passed (exit 0; no API files changed). `pnpm lint` (biome)
  green across 565 files (one pre-existing info, not from this change).
  Production build green; `bundle-budget` green with no update (initial
  197.96 KiB gzip, +0.01 KiB; lazy 1090.40 KiB, worker 412.08 KiB).
  `astro check` still cannot run on this VM (OOM, see the custom.6 note);
  bare `tsc --noEmit` on the web tsconfig again reports only the 13
  pre-existing `packages/types` errors and zero errors in web source.
- Tests at build time (custom.11): web 94 files, 1155 tests, all passed
  (exit 0) — first full run green, including the 3 new path-key tests in
  `ProjectNav.test.tsx` and the 3 new shared-project publish tests in
  `IssueDetail.test.tsx`; the 3 new `ProjectNav` tests were verified to
  fail on the old `ProjectNav` (revert check on pristine upstream: 10
  failures including the 3 new ones; the re-scoped `/feedback/src-1`
  test passes on old code as designed). API 134 files, 2423 tests, all
  passed (exit 0; no API files changed). `pnpm lint` (biome) green across
  565 files (one pre-existing info, not from this change; one
  `biome check --write` format fix in the new `ProjectNav` code, tests
  re-run green after it). Production build green; `bundle-budget` green
  with no update (initial 198.13 KiB gzip, +0.17 KiB from ProjectNav now
  shipping on the issue page; lazy 1090.40 KiB, worker 412.08 KiB).
  `astro check` still cannot run on this VM (OOM, see the custom.6 note);
  bare `tsc --noEmit` on the web tsconfig again reports only the 13
  pre-existing `packages/types` errors and zero errors in web source.
  `gen:docs` not run — no operations, schemas, or docs touched.
  `gen:docs` not run — no operations, schemas, or docs touched.
- Web tests at build time: 94 files, 1125 tests, all passed (exit 0).
  The first run after the rename showed 12 failing tests in 5 files
  (brand/share-view/Base/WikiPage fixtures still asserting the old
  "Projektor" deploy default, plus the new `tokens.restyle.test.ts`
  catching an "IBM Plex Sans" mention in its own comment in
  `tokens.css`); all fixed by updating the fixtures and the comment.
  Re-run green, no unhandled errors.
- API tests at build time (custom.6): 134 files, 2416 tests, all passed
  (exit 0), first run, after the `deriveBrandMark` fallback test was
  updated to "C". The v14 run below had shown 7 failing tests in 2 files:
  WikiPage label assertions still expected the literal "+ New page" /
  "+ Child page" text (the "+" is now a PlusIcon, so the assertions check
  the words without it), and 4 upstream IssueList date-range tests failed
  because the new `react` → `preact/compat` vitest alias makes
  `@testing-library/preact` rename `fireEvent.change` to `fireEvent.input`,
  which a Preact-core native `<select onChange>` never sees. Fixed with a
  `fireSelectChange` test helper that dispatches a genuine change event
  (test-only — the app is unaffected, real browsers dispatch real change
  events). Re-run green.
- `pnpm --filter @projektor/docs build` green (37 pages). `bundle-budget`
  green after `--update` accepted the deliberate Heroicons growth: new
  initial chunks ArrowRightIcon 0.36 KiB, CheckIcon 0.35 KiB,
  ChevronDownIcon 0.35 KiB, ChevronRightIcon 0.34 KiB,
  ExclamationTriangleIcon 0.44 KiB, InformationCircleIcon 0.42 KiB,
  LinkIcon 0.45 KiB, PlusIcon 0.35 KiB, compat.module.js 2.37 KiB
  (preact/compat, pulled in by the Heroicons components). Totals: initial
  195.90 KiB gzip, lazy 1090.40 KiB gzip, api worker 411.18 KiB gzip.
- Type-check: `pnpm turbo type-check` passes for every package except
  `@projektor/web`, whose `astro check` cannot run on this VM at all —
  it aborts with a V8 heap out-of-memory (exit 134) at the default heap
  and at 3 GB and 4 GB heaps, with and without a stale `dist/` present,
  and the host OS kills it at a 6 GB heap (the cell's shared-memory limit
  is ~6 GB). Five attempts, same outcome; the failure is the machine,
  not the code (the check loads the whole app into the TS language
  service). Substitutes run for custom.6: bare `tsc --noEmit` on the web
  tsconfig reports only the 13 pre-existing `packages/types` errors
  (missing Cloudflare Workers globals outside `astro check`) and zero
  errors in any web source file; `pnpm lint` (biome) is green across 565
  files; web tests (1125) and the production `astro build` both pass,
  and the build is what validates the `.astro` files. The v14 note below
  about `dist/` is superseded — removing `dist/` does not fix it here.
- `gen:docs` run (via the `tsx scripts/...` steps directly — nested pnpm
  hits the same EPERM); idempotent on a second run, no diff.

## What cf-build.sh does with this

If `bundle/` exists, `cf-build.sh` copies it over `vendor/` instead of
downloading the release named in `projektor.version`. The two HTML patch
scripts still run afterwards:

- `patch-web-slug.py` — the slug is already baked in by the build
  (`PUBLIC_WORKSPACE_SLUG=projektor`), so it verifies the baked slug is
  present everywhere and passes as a no-op. It still fails if neither the old
  nor the new pattern is found (upstream format change).
- `patch-web-ui.py` — GAMES logo only (custom.6: the Poppins injection is
  gone; the script now fails the build if "Poppins" appears anywhere in
  the bundle).

## Migrations

`bundle/migrations/` is the full set from `packages/db/migrations`, including
`0083_project_color.sql` (`ALTER TABLE projects ADD COLUMN color TEXT`) and
`0084_issue_assignees.sql` (the `issue_assignees` join table + backfill).
`wrangler d1 migrations apply` (via `cf-deploy.sh`) applies any not yet in
`d1_migrations`; 0083 was also applied to production D1 directly at deploy
time (Workers Builds does not run migrations) and its tracking row inserted —
see the deploy commit message. 0084 needs the same treatment at deploy time.

## Rebuilding

To rebuild after changing the source: re-run the build command above, copy
`dist/release-stage/{worker.js,web,migrations}` over this directory, update
the version string, and re-generate `../patches/source-changes.patch` from the
source checkout (`git diff HEAD` with new files added via `git add -N`).
