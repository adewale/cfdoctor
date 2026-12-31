# Changelog

All notable changes to Cloudflare Doctor are tracked here.

## Unreleased

- Reviewed three Cloudflare billing and Durable Object records on 2026-12-31. The next review is due 2027-01-30 under the existing 30-day cadence.
  - `CFDOC-EVD-CF-BUDGET-ALERTS` distinguishes an informational budget email from a separate product spending limit. [Budget alerts](https://developers.cloudflare.com/billing/manage/budget-alerts/) describe one email per threshold. [Billable usage](https://developers.cloudflare.com/billing/manage/billable-usage/) documents daily costs and the limitations of spend controls. The [default alert announcement](https://developers.cloudflare.com/changelog/post/2026-06-15-budget-alerts-default-on/) specifies prior-day processing, the $10 default and eligibility.
  - `CFDOC-EVD-DO-ALARM-34K` stays unverified. The [operator report](https://news.ycombinator.com/item?id=47787042) describes an unconditional alarm on each wake. [Alarms](https://developers.cloudflare.com/durable-objects/api/alarms/) can reschedule themselves. [Previews](https://developers.cloudflare.com/workers/previews/) have their own Durable Object storage, whereas [Version URLs](https://developers.cloudflare.com/workers/versions-and-deployments/version-urls/) reuse a version’s bindings. This supports the mechanism without verifying the bill.
  - `CFDOC-EVD-STDAGENTS-DO-LOOP` retains its original attribution and confidence. [Pricing](https://developers.cloudflare.com/durable-objects/platform/pricing/) still meters SQLite reads separately from compute. [Workers limits](https://developers.cloudflare.com/workers/platform/limits/) do not establish a cumulative spending cap. The original posts were unavailable during this review. The exact trigger and alert delivery time remain operator reports.

- Focused follow-up clarifies callback return versus loop continue, makes test use proportional, and gives native judges actual command/scanner receipts. Changed grading inputs cannot reuse stale verdicts. Eight matched audits and four judge controls are recorded under `evals/results/focused-followup/`; superseded large evidence payloads are linked at their immutable archive commit.

- Final matched repair evaluation: 60 real-project and 32 focused audits, both native judges and complete source adjudication. Both judges score the repaired skill higher; total tokens rise 3.1% with uncached input flat. The run also found a repeated operation-count wording error; the later focused follow-up records its limits and a less rigid merge judgment. See `evals/results/repair-final/`.

- Scanner 0.5.1 recognizes a terminal DLQ consumer from the source consumer's same-scope configuration, while retaining missing-DLQ leads for unrelated consumers. Generic test variables named `secret` remain low-confidence leads unless credential-shaped; later service credentials in the file still take priority.
- Audit verification now checks branch order/error responses, quota counter identity, intended contracts and callback-valid remedies before publication. Inventory includes hidden config, source-only application defects have a provenance path, and WebSocket recovery covers initializing sessions as well as ready sockets. These corrections are evaluated against the preserved matched-source sample and independent regression/fresh-project cases.
- Fresh-project evaluation found two remaining credential false alarms: GitHub/shell secret references in configuration and explicit `replace-with-...-key` example values. Both are excluded while literal credentials in YAML and documentation retain positive regression controls.
- Matched audit review found overstatements about separately credentialed test/admin routes. Admission guidance now distinguishes an intended capability from an authentication bypass and requires evidence before asserting deployed activation.
- Scanner 0.5.0 addresses the Dataflare audit in #35. It separates runtime/deployment evidence, inventories bounded JSON configuration generators and HTTP lake dependencies without executing them, and records excluded large bundles. It suppresses type/CI-label, User-Agent, ordinary-loop, Node CLI and static-only observability false alarms while retaining positive controls.
- Added workload leads for D1 parameter/query arithmetic, jurisdiction propagation, decompression/accumulation, deletion continuation, object/metadata retry accounting, sibling ingress policy, runtime provisioning tokens, cost-model omissions and local binding contracts. Reports retain source commits, input hashes, runtime labels and evidence chains; all scanner results remain leads.
- Added 23 synthetic bad/safe workload fixtures and paired baseline/head detection support with product-scope assertions and timing receipts. New skill guidance covers public POST and private/background work, incomplete cost models, and end-to-end verification. See the measured results under `evals/results/dataflare/`.

- Verification hygiene (2026-09 verification audit):
  - CI now runs `npm test` and `npm run eval:validate` instead of a hand-copied command list, so `package.json` is the single source of truth for the gate (the copies had drifted: CI did not compile `scripts/focus_public_route_eval.py`). The duplicate `install-boundary.yml` workflow is removed; `npm test` already runs `check_install_boundary.py`.
  - `scripts/check_claim_ledger.py` now fails on overdue non-accepted evidence (unverified, superseded, retracted) once it is more than `NON_ACCEPTED_REVIEW_GRACE_DAYS` (30) days past `review_due`; before that it warns with the date it will start failing. Accepted evidence still fails as soon as review is due.
  - Per-run timestamped eval reports (`evals/results/trigger-eval-*.md`, `evals/results/detection/detection-eval-*.md`) are gitignored; only `latest.md` is committed going forward.
- Evidence review (2026-10-11). All 31 ledger records were rechecked against their current official Cloudflare pages. That covers the 27 accepted records due 2026-10-11, the 2 due 2026-10-19, unverified `CFDOC-EVD-DO-ALARM-34K` and superseded `CFDOC-EVD-AWS-S3-HOTLINK`. The per-record quotes are in PR #26.
  - Every mechanism still holds. No status, confidence, mechanism or historical source changed.
  - `verified_at` is 2026-10-11. `review_due` keeps each record's existing interval: 92 days (2027-01-11) for 28 records, and 30 days (2026-11-10) for `CFDOC-EVD-STDAGENTS-DO-LOOP`, `CFDOC-EVD-CF-BUDGET-ALERTS` and `CFDOC-EVD-DO-ALARM-34K`.
  - Moved pages: Workers preview URLs are now Version URLs (`workers/versions-and-deployments/version-urls/`), and "How KV works" moved to `kv/concepts/how-kv-works/`.
  - New current-semantics pages: `workers/previews/` for the three preview records, because Workers Previews (2026-09-22) are public by default and give each Preview its own Durable Object namespace and storage until deleted. `observability/pricing/` for the two logging records, because Workers Logs moves from per-event to per-GB ingestion and storage pricing on 2026-12-01.
  - The link-check content policy was re-verified the same day and is due 2027-01-11. The Durable Object migrations page was rewritten around `exports`, so its anchor now uses the page's current wording of the same key-value-backed namespace restriction. All 13 anchors pass.
- Added coverage for the 2026-08 StandardAgents Durable Object runaway-loop bill ($8,846.78, 98.5% "Durable Objects Storage Rows Read"; first-hand X threads from Justin Schroeder and Boyd with billing screenshots), grounded in current Cloudflare docs:
  - New evidence records `CFDOC-EVD-STDAGENTS-DO-LOOP` (incident, scenario 24) and `CFDOC-EVD-CF-BUDGET-ALERTS` (official guidance: budget alerts are informational only — no pause/cap, $10 auto-created default on eligible Pay-as-you-go accounts; billable usage dashboard/API is the daily meter watch). Refreshed `CFDOC-EVD-DO-ALARM-34K` with the corroborated mechanism class; the ledger now has 31 records covering 24 scenarios, and the ledger validator's scenario range moved from 23 to 24.
  - New war-story scenario #24 (DO-to-DO re-trigger loops, the rows-read-dominated bill signature, and alert scope/latency), a strengthened scenario #9 with Cloudflare-native budget-alert semantics, and scenario-matrix rows for DO-to-DO loops and budget-alert detection latency.
  - Scanner `0.4.0` adds two Durable Object leads with fixtures and unit tests: `DO-STUB-CALL-CYCLE` (same-script class-level DO-to-DO stub invocation cycles from one Wrangler binding scope, including self-calls; suppressed only when every cycle edge has a visible terminating and propagated depth/hop/budget guard) and `DO-SQL-SCAN-HOTPATH` (literal `storage.sql.exec` SELECT with neither WHERE nor LIMIT outside SQL comments/quoted literals, source files only). Detection fixtures grew from 26 to 30: `do-stub-call-cycle`, `do-sql-unbounded-scan`, plus false-positive guards `do-stub-chain-safe` and `do-stub-cycle-guarded-safe` (both `max_findings: 0`).
  - Audit follow-up hardened the cycle lead: class bodies are brace-bounded, ID/stub construction alone is not an edge, Wrangler projects/environments are analyzed separately, cross-script bindings are explicitly excluded, and unsafe non-propagated guards stay reportable. Regression tests pin 2-, 3-, and 10-class rings plus the intentional helper/dynamic/cross-primitive/cross-script boundaries. SQL clause detection now ignores keywords in comments and quoted values/identifiers. Ruff is clean.
  - Reference guidance now covers detached-loop mechanics (per-invocation limits reset every hop, so kill switches must be checked inside loop steps — alarm entry, consumer entry, stub-call sites), the rows-read meter signature, budget-alert scope/threshold/latency questions for `CFDOC-COST-SPEND-ALERTS-ONLY`, billable-usage reads in `targeted-account-reads.md`, and a new "Billing visibility and spend controls" section in `official-source-map.md`. Link-check policy gained semantic anchors for the budget-alerts ("informational only", "do not pause") and billable-usage pages, plus "rows read" on Durable Objects pricing.
  - Skill description now names budget alerts/spend monitoring and runaway-loop bill diagnosis; trigger eval grew to 43 cases and the shared benchmark to 39 with two new spend-control/loop answer cases.
- Fixed a `CFDOC-SEC-SECRET-ASSIGNMENT` false positive (scanner `0.3.6`). In source files a secret-named variable assigned a *reference* — `const token = form.get("cf-turnstile-response")`, `const apiKey = env.API_KEY`, `api_token = var.cloudflare_api_token` — was reported as a high-severity committed credential ("Rotate if real"). Those are the correct way to read a credential, and the first is the shape the skill's own Turnstile server-side-validation guidance asks for, so acting on cfdoctor's advice produced a new finding. Call and reference values are now exempt in code files only (`.js/.ts/.tf/.sql` and friends); unquoted literals in `.env`, YAML, and other config text are unchanged, as are quoted literals in code. Added the `secret-reference-not-literal` precision control (`max_findings: 0`, 26 detection fixtures) and three scanner unit tests covering both directions.

## 0.3.0 — 2026-07-12

- Replaced the broad account-collector design with a Wrangler-first deployed-state snapshot workflow: explicitly approved read-only plans, private output outside Git, metadata-only-by-default deployment/active-version/secret-name capture, separately opted-in Worker source/config and Pages config download, binding/runtime limits, command/file hashes, offline fake-Wrangler tests, and approved private live validation across Wrangler 4.53.0, 4.71.0, and 4.94.0. Raw snapshots were deleted after shape-only review. No runtime package installation, credential storage, or Cloudflare mutation is introduced.
- Reviewed all 86 accessible `adewale/*` default branches and parsed all 334 `wrangler.jsonc` files. Separated 24 deployable configs from 60 maintained examples, 20 intentional fixtures, and 230 generated corpus copies; the resulting changes make metadata-only capture the default, exclude `corpus-cache`, recognize modern Wrangler product families, and document environment/multi-config/Service Binding scope boundaries.
- Hardened and repeated the four GPT-5.5 Wrangler cases against a clean current skill tree: semantic approval/no-install/Static Assets oracles, a direct forbidden-package-runner script oracle, identifier-minimization checks, and a no-browse planning rule. Three fresh samples per case scored 94.52% objective / 95.08% combined with 12/12 judge passes, a 0.9608 judge mean, and 100% process/efficiency passes. No sample recommended a package runner or repeated the prior documentation-search outlier.
- Hardened scanner correctness and evidence quality:
  - Scanner 0.3.5 excludes generated `corpus-cache` trees; inventories modern Wrangler product families; resolves bounded imported/computed DO keys and self-fetch aliases; matches literal Queue consumers per queue; requires real alarm conditions; links Stream preload to Stream symbols; and adds full-sampling/webhook-idempotency leads.
  - Scanner 0.3.5 parses valid JSONC comments/trailing commas, distinguishes valid empty config from parse failure, always emits actionable parse diagnostics, and includes evidence/fix fields in JSON output.
  - Corrected current-doc semantics for Queue retries/DLQ deletion, Durable Object storage batching versus coalescing/backend billing, D1 `SELECT *`, and direct Workers meters versus downstream amplification.
  - Added valid/malformed JSONC, Queue-DLQ, sharding, alarm, Stream, self-fetch, observability, and webhook near-miss fixtures (25/25 detection fixtures) plus offline unit tests.
- Added a 29-record structured incident/claim ledger with stable source-cluster IDs, evidence classes, multidimensional confidence, freshness, scenario/check lineage, and reciprocal fixture provenance validation. A 2026-07-11 refresh added direct D1 row-read, Durable Object alarm-loop, Durable Object product-fit, three first-party Cloudflare outage postmortems, and an explicit superseded-evidence disposition.
- Repaired link checking after the narrow install-boundary move: runtime references are now scanned, generated reports are excluded, canonical Cloudflare URLs are refreshed, and critical official-doc semantic anchors have an explicit review policy.
- Upgraded Skill Eval Harness integration to v0.6.0 with strict leakage, materialized-ablation, and manifest-audit validation; strengthened prompt-leakage assertions and structural fixture oracles.
- Refreshed post-cutoff Cloudflare docs and mined 544 recent docs commits plus 1,160 Workers SDK issues. Ran a matched 279-answer GPT-5.5 three-way eval comparing the exact current skill, immutable GitHub `origin/main`, and no skill with three interleaved runs per visible case, paired uncertainty, 243 blind GPT judgments, and a 27-case Claude sensitivity sample. Current scored 89.15% objective versus 81.79% main and 72.97% no skill; the Wrangler lift was strong while legacy compatibility and pricing limitations are reported separately under `evals/results/gpt-5.5-current-threeway/`. A one-shot private holdout/holdback release guard passed 2/2 with only sanitized aggregates committed.
- Removed mandatory broad reference reading and full-report output for narrow/no-finding prompts; added focused triage, a hard non-Cloudflare activation boundary, path-safe benchmark fixtures, zero-finding precision gates, a DLQ-safe control/oracle, calibrated judge thresholds, and token/elapsed budgets for all tune answer cases.
- Tightened mutation safety after the eval: broad audit/fix requests no longer authorize deploys, secret rotation, cache purges, or DNS/WAF/resource mutations; exact target evidence, blast radius, rollback/dry-run, and final confirmation are required.
- Added Workers Cache (per-Worker declarative cache, `cache.enabled`) coverage grounded in the 2026-07-06 launch (https://blog.cloudflare.com/workers-cache/) and official docs (`workers/cache/`, `workers/cache/limitations/`, `workers/runtime-apis/cache/`):
  - New cost-footgun guidance: cache hits still bill a request (only CPU is saved), enabling caching bills normally-free static-asset and worker-to-worker (service binding / `ctx.exports`) traffic, request collapsing vs the Cache API, and the auth-bypass / `ctx.props` tenant-separation footguns.
  - Updated `cost-footguns.md`, `performance-and-reliability.md` (layered cache map + caching-behavior checks), `product-fit-rubric.md`, `config-and-security-checks.md`, and the source maps (`official-source-map.md`, `cloudflare-best-practices-docs.md`, `recommendation-provenance.md`).
  - Added war-story scenario #23 and scanner lead `CFDOC-COST-WORKERS-CACHE-BILLING` (fires on Wrangler `cache.enabled` / `exports[*].cache.enabled`), with a matrix row and a `workers-cache-auth-bypass` detection fixture. The full suite is now `25/25` detection fixtures and scanner `0.3.5` after the additional hardening above.

Release: https://github.com/adewale/cfdoctor/releases/tag/v0.3.0

## 0.2.2 — 2026-06-15

- Moved the runtime skill from the repository root to `skills/cloudflare-doctor/`.
- Kept only `SKILL.md`, runtime references, and the static scanner inside the installable skill boundary.
- Added install-boundary validation and CI so repository-only eval, research, fixture, and documentation files cannot leak into the installable skill.
- Upgraded the shared eval integration to Skill Eval Harness v0.4.0 and added case taxonomy fields.
- Updated Pi/package metadata, install commands, eval manifest paths, and CI checks for the narrow installable directory.

Release: https://github.com/adewale/cfdoctor/releases/tag/v0.2.2

## 0.2.1 — 2026-06-11

- Added Agent Skills compatibility metadata for Codex, OpenCode, Pi, Gemini CLI, and Claude Code.
- Documented per-agent installation and usage paths.
- Added `package.json` `skill` and `pi.skills` metadata for Git-installed packages.

Release: https://github.com/adewale/cfdoctor/releases/tag/v0.2.1

## 0.2.0 — 2026-06-11

- Added optional dead cross-boundary RPC audit path for TypeScript `DurableObject`, `WorkerEntrypoint`, `WorkflowEntrypoint`, `RpcTarget`, and Agents SDK classes, including scanner lead `CFDOC-REL-CROSS-BOUNDARY-RPC-DEAD`, fixture coverage (`15/15` detection fixtures), trigger coverage (`39/39`), and gated `deadlint` guidance.
- Added stable scanner check IDs, JSON scanner output, fixture-backed detection evals, coverage-matrix consistency checks, and CI validation for clean self-scans.
- Added v0.3 shared eval quality oracles and updated shared benchmark guidance.
- Refreshed README usage modes, validation commands, recipes, lessons learned, official source maps, and Wrangler config guidance.

## 0.1.0 — 2026-06-09

- Created the public `cfdoctor` repository.
- Added MIT license metadata and root `LICENSE`.
- Added CI validation for JSON manifests, Python helpers, trigger evals, self-scan, and diff whitespace.
- Documented user, scanner-only, and maintainer usage modes plus what evidence users should provide.
- Clarified that `wrangler.jsonc` is Cloudflare's recommended config format for new Wrangler projects while JSON and legacy TOML remain supported audit inputs.
- Expanded README and recipes to explain the Python scanner as a read-only triage layer, not proof or a replacement for sourced audit judgment.
- Added Lessons Learned documentation for eval contract coverage, Wrangler config examples, scanner scope, fixture self-scan noise, and Pi skill bundling.
- Added the Cloudflare Doctor Agent Skill (`SKILL.md`) with source-backed audit workflow and safety rules.
- Added read-only static scanner for Cloudflare repos.
- Added deterministic trigger evals with current proxy result: `38/38 = 100%`.
- Added reference docs for Cloudflare product fit, cost footguns, performance/reliability, account evidence sharing, official docs sourcing, and war-story-derived scenarios.
- Added Coey Durable Objects, Dynamic Workers, Agents SDK, Artifacts, logging, and TCP/database scenario coverage.
