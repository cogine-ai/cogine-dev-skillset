# Cogine Dev Skillset

Curated development skills for the Cogine team.

This repository is organized as a multi-skill collection for tools in the `skills.sh` ecosystem.

Repository: `https://github.com/cogine-ai/cogine-dev-skillset`

License: Apache-2.0 for original Cogine-authored material, with third-party notices tracked in [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md).

## Install

Recommended for the team: install the whole collection.

```bash
npx skills add https://github.com/cogine-ai/cogine-dev-skillset
```

Install only the skills you need for a workflow:

```bash
npx skills add https://github.com/cogine-ai/cogine-dev-skillset --skill gh-issue-priority-handoff
npx skills add https://github.com/cogine-ai/cogine-dev-skillset --skill check-compiler-errors
npx skills add https://github.com/cogine-ai/cogine-dev-skillset --skill fix-ci
npx skills add https://github.com/cogine-ai/cogine-dev-skillset --skill local-ultra-review
npx skills add https://github.com/cogine-ai/cogine-dev-skillset --skill babysit-pr leaving-pr-comments
npx skills add https://github.com/cogine-ai/cogine-dev-skillset --skill file-pr
npx skills add https://github.com/cogine-ai/cogine-dev-skillset --skill ai-slide-templates
npx skills add https://github.com/cogine-ai/cogine-dev-skillset --skill founder-office-hours
npx skills add https://github.com/cogine-ai/cogine-dev-skillset --skill backlog-ready-spec
npx skills add https://github.com/cogine-ai/cogine-dev-skillset --skill ai-app-security-audit
npx skills add https://github.com/cogine-ai/cogine-dev-skillset --skill plan-devex-review
npx skills add https://github.com/cogine-ai/cogine-dev-skillset --skill vesper-cli
```

The `skills` CLI supports installing a whole repository collection with `npx skills add owner/repo` or `npx skills add <github-url>`. See the official [CLI docs](https://skills.sh/docs/cli), [FAQ](https://skills.sh/docs/faq), and a concrete collection example in [Trigger.dev's docs](https://trigger.dev/docs/skills).

To install the tstack workflows on their own, select all nine so dependent skills
are available together:

```bash
npx skills add cogine-ai/cogine-dev-skillset \
  --skill babysit-pr council file-pr full-send full-stop leaving-pr-comments modernize sol-loop takeover
```

The tstack skills are maintained in the
[Coding Engineer Marketplace bundle](https://github.com/cogine-ai/marketplace/tree/main/plugins/coding-engineer-skills).
Use its plugin installation if it is already your source for these skills.

### Retired PR workflows

- Use `babysit-pr` to follow PR checks and reviews and `fix-ci` to repair failing checks in place of `loop-on-ci`.
- Create your branch and commit your changes as usual, then use `file-pr` to open the PR in place of `new-branch-and-pr`.
- Use `babysit-pr` to follow a PR through review. Scheduled review loops with persistent tracking of handled feedback are still available from the [standalone `loop-on-pr-review-and-fix` repository](https://github.com/cogine-ai/loop-on-pr-review-and-fix).

## Repository Layout

```text
skills/
  <skill-name>/
    SKILL.md
docs/
  inventory.md
  provenance.md
```

All publishable skill names use `kebab-case`.

## Included Engineer Skills

Recommended order for day-to-day engineering work:

| Skill | Purpose | Status |
|---|---|---|
| `gh-issue-priority-handoff` | Prioritize issues and generate delegation briefs | included |
| `backlog-ready-spec` | Turn vague product requests or issues into implementation-ready specs | included |
| `get-pr-comments` | Fetch and summarize PR feedback | included |
| `local-ultra-review` | Run Ultra Review-style local code review with worktrees, reviewer lenses, verifier gating, dedupe, and ranked findings | included |
| `founder-office-hours` | Stress-test founder product ideas and produce planning handoffs | included |
| `planmode-engineer` | Engineering plan review | included |
| `planmode-ceo` | Founder/CEO-style plan review when product direction matters | included |
| `plan-devex-review` | Plan-stage review for API, CLI, SDK, MCP, plugin, integration guide, getting-started documentation, and developer onboarding design | included |
| `check-compiler-errors` | Compile and type-check validation loop | included |
| `deslop` | Clean up AI-generated code slop | included |
| `slow-is-fast` | Research, plan, then code with evidence-based workflow | included |
| `investigate` | Root-cause debugging workflow for failures and flaky behavior | included |
| `vercel-react-best-practices` | React and Next.js performance guidance | included |
| `supabase-postgres-best-practices` | Supabase and Postgres schema, query, and performance guidance | included |
| `get-cookies` | Import browser cookies for authenticated QA | included |
| `site-design-audit` | Report-only live site design audit | included |
| `site-design-fix` | Design audit and targeted fix loop | included |
| `run-smoke-tests` | Playwright-based smoke verification | included |
| `qa-only` | Report-only browser QA with health score, evidence, and repro steps | included |
| `devex-review` | Live developer experience audit for API, CLI, SDK, and developer docs onboarding | included |
| `security-best-practices` | Security review guidance with framework references | included |
| `ai-app-security-audit` | AI application security review for LLM, agent, RAG, tool, and cost risks | included |
| `fix-ci` | Diagnose and fix failing CI jobs | included |
| `fix-merge-conflicts` | Resolve merge conflicts safely | included |
| `peer-review` | Run an independent Codex CLI second-opinion review | included |
| `review-and-ship` | Review, fix, and ship via PR | included |
| `babysit-pr` | Follow a PR through CI and review to a requested outcome | included |
| `council` | Get independent reviews from three model providers | included |
| `file-pr` | Open or update a PR for a prepared branch | included |
| `full-send` | Complete, verify, review, and merge a change | included |
| `full-stop` | Explicitly prepare a PR for the user to merge | included |
| `leaving-pr-comments` | Format comments posted on a user's behalf | included |
| `modernize` | Reassess an old PR and rebase it when still useful | included |
| `sol-loop` | Refine a change through iterative GPT Sol review | included |
| `takeover` | Continue an existing PR, branch, or agent task | included |
| `clawpacker` | Package, export, import, and restore portable OpenClaw agents | included |
| `npm-release-pipeline` | Safe npm package release workflow with readiness checks, pack/publish verification, tags, GitHub Releases, and issue/epic closure | included |
| `vesper-cli` | Authenticate with Feishu, discover authorized projects and services, and query remote logs through the Vesper CLI | included |
| `image2-with-codex` | Route image generation to the local image2-with-codex HTTP service (Codex CLI image generation) | included |
| `ai-slide-templates` | Build polished browser-openable HTML slide decks from Cogine AI templates | included |

## Xianyu Skill Bundle

These three skills form a small Xianyu workflow stack:

- `xianyu-api-client-skill`: foundational API client and auth/signing layer.
- `xianyu-product-manager-skill`: product creation, listing management, and optimization workflows.
- `xianyu-automation-skill`: higher-level store automation and operations built on the other two skills.

## Notes

- Local private aliases may use underscores on your machine; the public repo normalizes names to `kebab-case`.
- Some skills in the local machine are marketing, SEO, or personal workflow skills. They are intentionally excluded from this repo.
- Archived skills live under `archived/skills/` and are not part of the public installable skill set.
- Provenance and licensing notes are tracked in [docs/provenance.md](./docs/provenance.md).
