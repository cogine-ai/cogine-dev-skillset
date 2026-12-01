# Local Skill Inventory Review

This document records which local skills should be part of `cogine-dev-skillset`.

## Included In V1

- `gh-issue-priority-handoff`: Good for issue triage and delegation.
- `backlog-ready-spec`: Good for turning vague requests, roadmap bullets, and rough issues into ready implementation specs or GitHub issue bodies.
- `get-pr-comments`: Useful for PR iteration and feedback intake.
- `local-ultra-review`: Useful for deep pre-merge local code review with isolated worktrees, reviewer lenses, verification, dedupe, and severity-ranked findings.
- `babysit-pr`: Follow a PR through checks and review to the requested outcome. Uses `leaving-pr-comments` for authorized replies.
- `founder-office-hours`: Useful for founder-level product interrogation, target user selection, product-form decisions, and handoff before spec or architecture.
- `planmode-engineer`: High-value plan review workflow for engineering execution.
- `planmode-ceo`: High-value plan review workflow for founder or product direction when scope decisions matter.
- `plan-devex-review`: Useful for plan-stage review of API, CLI, SDK, MCP, plugin, integration guide, getting-started documentation, and developer onboarding design.
- `file-pr`: Open or update a PR for a prepared branch.
- `check-compiler-errors`: Strong general development utility.
- `deslop`: Useful for cleaning generated or messy code.
- `slow-is-fast`: Good evidence-first workflow for moderate and complex engineering tasks.
- `investigate`: Strong root-cause debugging workflow for failures and flaky behavior.
- `vercel-react-best-practices`: Explicitly retained React and Next.js performance guidance.
- `supabase-postgres-best-practices`: Explicitly retained Supabase and Postgres performance guidance.
- `get-cookies`: Useful for authenticated QA and browser-session reuse.
- `site-design-audit`: Valuable report-only UI and design audit workflow.
- `site-design-fix`: Valuable design audit plus fix loop for frontend work.
- `run-smoke-tests`: Valuable verification workflow.
- `ui-proof-screenshot`: Codex-specific static evidence capture for real in-app Browser flows, kept separate from functional browser verification.
- `ui-proof-video`: Codex-specific optional video recording, background review, and visible playback for owner-facing UI proof.
- `qa-only`: Useful report-only browser QA workflow with health score, screenshot/evidence expectations, and reproduction steps.
- `devex-review`: Useful live developer experience audit for APIs, CLIs, SDKs, plugins, and getting-started documentation.
- `security-best-practices`: Useful security review checklist.
- `ai-app-security-audit`: Useful for AI application security audits covering prompt, tool-call, RAG, model-output, credential, cost, and agent/skill supply-chain risks.
- `fix-ci`: High-frequency engineering workflow.
- `fix-merge-conflicts`: High-frequency engineering workflow.
- `peer-review`: Useful second-opinion review workflow using Codex CLI.
- `review-and-ship`: Good end-to-end shipping flow.
- `clawpacker`: Useful for packaging and transferring portable OpenClaw agent bundles.
- `npm-release-pipeline`: Useful generic npm release workflow covering readiness checks, package-content validation, publish, tags, GitHub Release, and release issue closure.
- `xianyu-api-client-skill`: Foundational Xianyu/Goofish API client skill covering authentication, signing, and common endpoint access.
- `xianyu-product-manager-skill`: Xianyu product-management workflow for creating, managing, and optimizing AI service listings.
- `xianyu-automation-skill`: Xianyu automation workflow for store operations, monitoring, and lifecycle automation built on the API and product-management skills.
- `image2-with-codex`: Routes image-generation requests to the local image2-with-codex HTTP service (Codex CLI backend).
- `ai-slide-templates`: Guides agents through the Cogine AI slide-template workflow: clone/read the template repository, select a template by metadata, assemble a browser-openable HTML deck, and verify the result.

## Retired From The Collection

- `loop-on-ci` and `new-branch-and-pr` were retired in favor of `babysit-pr`, `fix-ci`, and `file-pr`. See [historical provenance](./provenance.md#verified-sources--2026-09-16) for their Cursor source.
- `loop-on-pr-review-and-fix` was retired in favor of `babysit-pr` for day-to-day PR follow-up. The [standalone repository](https://github.com/cogine-ai/loop-on-pr-review-and-fix) still provides the scheduled review loop.

## Archived

- `solus-product-master`: Archived in favor of `founder-office-hours` for this public skillset. The source remains under `archived/skills/solus-product-master/` for reference.

## Useful But Not For This Repo

- `analytics-tracking`
- `competitor-alternatives`
- `free-tool-strategy`
- `launch-strategy`
- `onboarding-cro`
- `pricing-strategy`
- `product-marketing-context`
- `content-creator`
- `content-research-writer`
- `seo-audit`
- `seo-geo`
- `sora`
- `ai-brand-icons`
- `web-design-guidelines`
- `autonomous-styling`
- `audit-website`
- `pdf`
- `skill-creator`
- `find-skills`
- `weekly-review`
- `what-did-i-get-done`

These are intentionally outside this repo's current included-skill scope. Some are marketing or content oriented, and some are useful engineering skills that were still excluded to keep this collection aligned with the agreed V1 boundary.
