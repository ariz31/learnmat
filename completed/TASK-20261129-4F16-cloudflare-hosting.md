---
id: TASK-20261129-4F16
title: Migrate development viewer hosting to Cloudflare
status: completed
priority: high
created: 2026-11-29
completed: 2026-11-29
claimed_by: codex
branch: task/TASK-20261129-4F16-cloudflare-hosting
pr: 38
coordination: shared
block_reason: null
write_scope:
  - wrangler.jsonc
  - site/_headers
  - scripts/build_site.py
  - docs/HOSTING.md
  - README.md
  - AGENTS.md
read_scope:

forbidden_scope:

depends_on:

conflicts_with:

---

## Objective

Serve the existing LearnMat development viewer on Cloudflare Workers with a repeatable source-controlled build.

## Current problem

The Vercel project is disabled, and the existing viewer build has been verified on Cloudflare. Its source needs to describe the deployed platform, assets directory, and catalog revalidation.

## Acceptance criteria

- The existing Python build produces the same catalog and viewer in `dist/` and copies the Cloudflare response headers.
- The Workers build configuration publishes that directory through the `learnmat` Worker.
- The viewer and catalog return HTTP 200 from the Cloudflare endpoint.

## Out of scope

- Asset approval, licensing changes, public gallery design, and changes to catalog content or preview permissions.

## Validation required

- Run the task ledger validator, the Python catalog build, Wrangler's deployment dry run, and HTTPS checks for the deployed viewer and catalog.

## Notes

The development viewer keeps its existing review labels. The catalog build still requires a separate approval process for public reuse.

Validation passed for the task ledger, all 34 metadata records, the generated 31-item development viewer, and the Wrangler dry run. The live viewer and catalog returned HTTP 200. The catalog returned the expected revalidation and MIME protection headers.
