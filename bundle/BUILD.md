# bundle/ — locally built Projektor bundle (v0.11.4-custom.4)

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

## How it was produced

Source: `TAJD/projektor` at v0.11.4, plus the local changes in
`../patches/source-changes.patch` (applied as working-tree edits in the source
checkout; the source repo has no remote to push them to, so the patch file is
the record — re-apply it to a clean v0.11.4 checkout to reproduce).

Build (from the source repo root):

```bash
PUBLIC_WORKSPACE_SLUG=projektor bash scripts/build-release.sh v0.11.4-custom.4
```

That runs `pnpm --filter @projektor/web build` and the API dry-run bundle, and
stages `worker.js`, `web/`, `migrations/` under `dist/release-stage/`. Those
three were copied here verbatim.

- Web tests at build time: 92 files, 1119 tests, all passed (exit 0).
- API tests at build time: 134 files, 2415 tests, all passed (exit 0). The
  first full run showed 5 failures in the PROJ-1018/1017/1112 round-trip and
  shape tests — getIssue's assignees load was a separate query (3 round trips
  instead of 2) and seeded issues carried no join row. Fixed by folding the
  assignees SELECT into getIssue's existing batch (still 2 round trips) and
  making `seedIssue` write the join row a created issue would have; the
  query-plans test's expected shape now includes `assignees`. Re-run green.
- `pnpm --filter @projektor/docs build` green (37 pages). `bundle-budget`
  green after `--update` accepted the deliberate growth: IssueList.js
  +1.03 KiB, IssueDetail.js +0.6 KiB, MultiSelect.js 1.26 KiB new (the new
  multi-select), ResourceLimits.js 1.30 KiB + project-color.js 0.35 KiB new
  (custom.1/2 chunks never baselined until now).
- Type-check (`tsc --noEmit` per package; `pnpm turbo type-check` itself
  fails on this machine because nested pnpm tries to self-install
  pnpm@10.18.0 and hits an EPERM chown — run the per-package checks with
  `npm_config_manage_package_manager_versions=false`) and lint
  (`pnpm lint`) green. Note: `astro check` OOMs when a stale `apps/web/dist/`
  is present (it type-checks the built output too) — the check was run with
  `dist/` removed, as on a fresh checkout.
- `gen:docs` run (via the `tsx scripts/...` steps directly — nested pnpm
  hits the same EPERM); idempotent on a second run, no diff beyond the new
  resource-limits endpoint's footprint.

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
