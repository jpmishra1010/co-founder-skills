# Changelog

## 1.2.0 — 2026-12-14

- Added a `finance` workflow (cash, runway scenarios, revenue health, pricing,
  recurring spend, collections drafts, professional-question packets) with its
  principles, review contract, `finance-review.md` template and `co-founder-finance`
  wrapper. It moves no money and gives no tax, legal or investment advice.
- Added `metrics.json` (defined metrics, north star, dated sourced snapshots) and
  `commitments.json` (promises actually made, with due dates and statuses) to
  project context. `init` creates them in new and existing projects.
- `cf.py brief` now ranks open, at-risk and missed commitments; new `cf.py metrics`
  reports latest values, change, trend and staleness from recorded snapshots only.
- Founder-brief, sales and customer-care now read or record commitments.
- Added model-evaluation specifications FN01–FN04, BR03 and SA03 (not run).
- Rewrote the README title and opening and the skill descriptions so they say
  plainly which hosts the pack serves. Fixed the wrapper description grammar.
- Install commands now name the published repository `jpmishra1010/co-founder-skills`.
- Added a static landing page and an owner-approval launch checklist under
  `docs/site/`. The landing page is published on GitHub Pages; no search ranking is
  claimed.
- Fixed: on macOS, output paths in the system temp folder were rejected as linked
  paths, because `/var` and `/tmp` are OS-owned links to `/private`. Only those two
  exact links are now accepted, on macOS only; every other symlink or junction is
  still rejected. The macOS CI job passes again.
- Contributor docs now name the actual validation script, `scripts/validate.py`.
- Regenerated `FILE_MANIFEST.json` for this release.

## 1.1.1 — 2026-09-23

- Made the external `npx skills add` route the primary public installation method.
- Retained the conservative Python installer as an offline fallback; clarified that
  Python remains required for executing project/brand/evidence helpers.
- Documented local/GitHub sources, core/shortcut dependencies, manager migration,
  third-party telemetry, and publication acceptance. No custom npm package added.
- Included MIT license text in each installable skill and notices in the core.
- Added isolated-directory distribution tests without changing approved creative
  source, workflows, examples or helper implementations.
- Registry access was unavailable; real npx installation remains unverified.

## 1.1.0 — 2026-09-23

- Added explicit project resolution, optional multi-project registry and separate
  product/personal brand/surface profiles. Exact assets carry project IDs and hashes.
- Added scoped asset inventory, task binding and stale-context checks. General work
  avoids loading creative assets. Existing schema-1 brand records are preserved.
- Added principles and review contracts for all 12 workflows, plus a structural
  quality gate that cannot claim human approval or certify visual/security quality.
- Reworked creative guidance into four disciplines with actual reference inspection,
  concept/storyboard approval, source-preserving production, critique and revision.
- Replaced featured v1 visuals with an original connected UI/post/motion example,
  a distinct second-brand fixture and an optional trusted-HTML local renderer.
- Revised mobile details after inspection and added interaction/isolation checks.
- Expanded helper tests and model-evaluation specifications. Model scenarios remain
  not-run; source-film/full audiovisual and live-host limits remain explicit.
- Added migration, project-setup, workflow-audit, craft and updated rendering docs.

## 1.0.0 — 2026-09-23

Initial skill pack with 12 workflows, private context templates, conservative
installer, bounded local helpers and simple creative smoke fixtures. Its featured
visuals did not meet the requested creative standard and are deprecated in 1.1.
