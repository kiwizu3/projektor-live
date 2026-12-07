# bundle/ — locally built Projektor bundle (v0.11.4-custom.5)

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

## How it was produced

Source: `TAJD/projektor` at v0.11.4, plus the local changes in
`../patches/source-changes.patch` (applied as working-tree edits in the source
checkout; the source repo has no remote to push them to, so the patch file is
the record — re-apply it to a clean v0.11.4 checkout to reproduce).

Build (from the source repo root):

```bash
PUBLIC_WORKSPACE_SLUG=projektor bash scripts/build-release.sh v0.11.4-custom.5
```

That runs `pnpm --filter @projektor/web build` and the API dry-run bundle, and
stages `worker.js`, `web/`, `migrations/` under `dist/release-stage/`. Those
three were copied here verbatim. (`pnpm` is at `~/.local/bin/pnpm`, not on
PATH — prefix the build with `PATH="$HOME/.local/bin:$PATH"`.)

- Web tests at build time: 93 files, 1120 tests, all passed (exit 0).
- API tests at build time: 134 files, 2416 tests, all passed (exit 0). The
  first full run after the icon swap showed 7 failing tests in 2 files:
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
- Type-check (`tsc --noEmit` per package; `pnpm turbo type-check` itself
  fails on this machine because nested pnpm tries to self-install
  pnpm@10.18.0 and hits an EPERM chown — run the per-package checks with
  `npm_config_manage_package_manager_versions=false`) and lint
  (`pnpm lint`) green. Note: `astro check` OOMs when a stale `apps/web/dist/`
  is present (it type-checks the built output too) — the check was run with
  `dist/` removed, as on a fresh checkout.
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
- `patch-web-ui.py` — Poppins font + GAMES logo, unchanged.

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
