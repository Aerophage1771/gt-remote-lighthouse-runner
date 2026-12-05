# GT Remote Lighthouse Runner

**Purpose:** Record what this harness did; it is no longer used.
**Audience:** Germaine and coding agents.
**Status:** historical
**Source of truth:** no; kept for reference
**Last reviewed:** 2026-12-05
**Related docs:** [Codebase map](./docs/codebase/ARCHITECTURE.md)

> Retired. The Remote Lighthouse release gate last ran on August 1, 2026, and the website it measured moved off Netlify in October 2026. Nothing has used this harness since; only dependency updates have run. Business_Planner's workspace records list it for consolidation. The local folder moved to `~/Code/_archive/projects/` on December 5, 2026.

This public repository contains only the generic release-performance harness. It contains no student records, course source, private application code, or credentials.

The workflow provides two remote tiers:

- `diagnostic`: one mobile and one desktop measurement for selected route IDs.
- `baseline` or `candidate`: eight routes, two device profiles, and five measurements per route/profile, for 80 total Lighthouse measurements.

Every worker validates the target site's `/release-meta.json` before measuring. Every raw report records the exact course commit SHA, immutable Netlify deploy URL, Netlify release ID, route manifest version, Lighthouse version, route, profile, and run number.

Choose `performance/routes.website.v1.json` in the workflow for the eight-route GermaineTutoring public-site gate. Choose `performance/routes.v1.json` for the complete course package. Both manifests preserve the same 16-worker and 80-measurement authoritative standard, and the selected manifest is passed to validation, matrix creation, every worker, and final aggregation.

Candidate mode downloads an earlier baseline artifact by workflow run ID and enforces the versioned thresholds in `performance/routes.v1.json`. Lighthouse is only one production gate. Dashboard, student, Obi, blog, analytics, and exact-deploy reviews remain mandatory in the private release package.

When GitHub-hosted runners are unavailable at the account level, the same shard implementation runs on isolated Netlify branch-deploy workers. Branches use the form `lh-<route-id>-<profile>`. Each Netlify build runs only one route/profile pair and publishes five raw JSON reports, five HTML reports, a shard manifest, and worker identity metadata.

`npm run collect:netlify -- ...` downloads each immutable worker deploy, verifies the shared course and runner identity, retains every raw report, and creates the combined validated release report. The collector uses the authenticated Netlify CLI session. It never stores an access token in the repository or artifacts.
