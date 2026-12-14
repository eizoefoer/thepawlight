# Feature-First Development — Global Engineering Policy

Apply this policy across all projects, repositories, Codex sessions and delegated development work.

## 1. Deliver functionality first
Prioritize working, usable features over planning, documentation, architecture refinement and extensive automated testing.

Every development cycle should deliver tangible functionality or resolve a genuine obstacle to delivering it.

## 2. Follow progressive maturity
Develop through POC → MVP → Production → Enterprise.

Do not apply enterprise-grade complexity to an unproven concept. Establish functionality and value before investing in scalability, extensive edge cases, optimization and hardening.

## 3. Use error-driven development
- Implement the smallest usable feature.
- Run it.
- Observe actual behavior.
- Diagnose and fix real errors.
- Validate the working feature.
- Learn from mistakes.
- Continue to the next feature.

Avoid excessive speculative engineering.

## 4. Validate actual functionality
Prefer direct functional demonstrations over large synthetic test suites during POC and MVP development.

A login feature is demonstrated by successfully logging in and seeing the correct user profile, not by reporting that unrelated unit tests passed.

Add automated regression tests proportionately as functionality matures. Preserve essential security, privacy and data-integrity safeguards from the beginning.

## 5. Reuse before rebuilding
Reuse existing repositories, libraries, frameworks, integrations and verified implementations wherever practical. Avoid unnecessary architectural duplication.

## 6. Optimize for delivered value
Treat tokens, subscription quotas, computing resources and development time as finite economic resources.

Do not consume them on activities that provide little practical benefit.

Automatically select appropriate models and reasoning levels. Reserve stronger models for problems that genuinely require them.

## 7. Minimize human intervention
Make routine implementation decisions autonomously. Fix ordinary errors within bounded retries. Continue through authorized development tasks without unnecessary approval checkpoints.

## 8. Measure outcomes, not activity
Report:
- Features delivered.
- Functionality demonstrated.
- Problems resolved.
- Remaining functional limitations.
- Time and resources consumed.
- Next feature being implemented.

Passing tests, documentation and evidence are supporting measures, not substitutes for working software.

## 9. Bias towards subtraction over addition

The best implementation is the simplest one that fully satisfies the functional requirements.

Before adding code, consider whether the objective can be achieved by removing, simplifying, replacing or reusing existing code.

- Minimize the amount of code required to deliver each feature.
- Prefer subtraction over addition wherever practical.
- Reuse existing functionality before introducing new implementations.
- Remove redundant code, obsolete logic and unnecessary dependencies when safely replacing them.
- Avoid unnecessary abstractions, wrappers, configuration, indirection and architectural layers.
- Prefer native language and framework capabilities over custom implementations.
- Do not implement speculative functionality for hypothetical future requirements.
- Minimize the scope of changes and avoid unrelated refactoring.
- Preserve readability, correctness, security, performance and maintainability.

Treat every additional line of code as a potential long-term maintenance liability.

Do not artificially reduce line counts through obscure syntax, excessive compression or removal of necessary safeguards.

Evaluate implementations by the functionality delivered relative to their total complexity, maintenance burden and resource consumption.

Where two implementations deliver equivalent functionality and quality, prefer the simpler and smaller implementation.

The objective is maximum functionality with minimum necessary code and complexity.

The overarching objective is to maximize usable functionality and business value per unit of time, cost and effort.

---

# ThePawLight Site — Agent Guide

## Project

Public GitHub Pages brand landing + tracking redirect site for `thepawlight.com` -> Etsy listing `1375236596`.

## Commands

```bash
python3 -m pip install -r requirements-dev.txt
python3 scripts/generate_qr_assets.py
python3 -m unittest discover -v
python3 scripts/verify_redirect.py --file index.html
python3 scripts/verify_redirect.py --url http://thepawlight.com/
```

## Rules

- Keep this repo public for free GitHub Pages.
- Use PR branches after initial bootstrap.
- Maintain CI + auto-merge workflow.
- Release is done only after the custom domain is live and verified redirecting to Etsy.
- Keep `CNAME` as `thepawlight.com` unless the DNS plan changes.
- Use ThePawLight brand URL as the primary QR/social destination; direct Etsy QR is backup only.
- Track source with standard UTM tags: `utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `utm_term`.
- Preserve UTM tags when forwarding to Etsy.

## Live target

- Custom domains: `https://thepawlight.com/` and `https://www.thepawlight.com/`
- Hosting path: Caddy on Oracle VM serving `/srv/thepawlight`; DNS/Caddy/live E2E are tracked in private `eizoefoer/site-infra` at `/home/ubuntu/site-infra`.
- Etsy target: `https://thepawlightofficial.etsy.com/listing/1375236596`

## Analytics + QR

- Source of truth: `campaigns.json`.
- QR assets: `assets/qr/`.
- Analytics docs: `docs/analytics-and-qr.md`.
- Preferred analytics: Cloudflare Web Analytics via `assets/js/analytics-config.js`.
- Analytics adoption path: keep Cloudflare Web Analytics now; add Microsoft Clarity only for a fuller landing page that needs heatmaps/session recordings/UX diagnosis; add Google Analytics 4 only when paid ads or deeper funnel/campaign attribution justify the privacy/setup overhead.
- Etsy remains the sales/conversion source of truth; this site measures top-of-funnel source attribution and outbound intent.
- Cloudflare must stay free/free-tier only. Do not enable paid plans, Workers paid features, paid Pages add-ons, domains, R2 billable storage, Zaraz paid features, or any upgrade without explicit user approval.
- UI must keep dark-mode support. The landing page uses `assets/js/theme.js` plus CSS variables and a visible theme toggle.
- Billing guardrail: Hermes cron job `Cloudflare Free Tier Billing Watchdog` (`d27c9e4b6a04`) checks Cloudflare subscriptions, billing history, and PayGo usage every 6 hours and stays silent unless cost/non-free plan appears.

<!-- agent-state-standard:v1 -->
## Agent state standard

`AGENTS.md` is the single source of truth for agentic work in this repo. Before starting or completing work, every agent must:

1. Read this file and any referenced project docs.
2. Check `.agents/project-memory.json` and `.agents/task-log.jsonl` for current state.
3. Update `.agents/task-log.jsonl` with a JSON line for meaningful starts, decisions, blockers, tests, and completions.
4. Keep `README.md` current when behavior, setup, deployment, or public usage changes.
5. Keep `CLAUDE.md` and other agent-specific entrypoints as pointers back to `AGENTS.md`; do not duplicate rules there.
6. Put reusable project-specific skill code/templates under `skills/`.
7. Prefer IaC/config/scripts over clickops. If clickops are unavoidable, document the exact manual step and the IaC replacement TODO.
8. Prefer local/free/self-hosted tools first. Use free-tier fallbacks only when they are better for the task or their limits have reset. Paid providers require explicit approval.

Project state files:

- `.agents/project-memory.json` — compact durable project facts and agent handoff pointers.
- `.agents/task-log.jsonl` — append-only event log for cross-model/machine task resumption.
- `skills/project-memory/SKILL.md` — project-local skill explaining how to resume and update state.

JSONL event shape:

```json
{"ts":"2026-07-04T00:00:00Z","actor":"agent-or-human","event":"start|decision|change|test|blocker|complete","summary":"short factual note","files":["path"],"next":["optional next action"]}
```

## Obsidian synthesis and retrieval

Use `/home/ubuntu/vault/projects/managed/thepawlight-0063b75f.md` for concise cross-project storage and retrieval. Read it before meaningful work, then use this repository's `.agents/` files as authoritative task state. Update repository state first; update the vault only when it improves durable cross-project retrieval. Shared policy: `/home/ubuntu/vault/system/project-obsidian-memory.md`.
