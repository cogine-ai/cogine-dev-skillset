# Provenance And Licensing Notes

This repository is intended for public publication, so skill provenance matters.

## Verified Sources — 2026-09-16

- `check-compiler-errors`, `deslop`, `fix-ci`, `fix-merge-conflicts`, `get-pr-comments`, `loop-on-ci`, `new-branch-and-pr`, `review-and-ship`, and `run-smoke-tests` match [Cursor's official cursor-team-kit](https://github.com/cursor/plugins/tree/c1c0a32802223f4be824112dd83d33ad29a8b26c/cursor-team-kit/skills). All nine repository entries are synchronized byte-for-byte to that pinned source. `fix-ci`, `loop-on-ci`, and `review-and-ship` receive upstream behavior updates; `get-pr-comments` only changes its final newline. Retain the Cursor MIT notice.
- `planmode-ceo`, `planmode-engineer`, `get-cookies`, `site-design-audit`, and `site-design-fix` are GStack-derived local adaptations. Their earliest repository versions at `02bb615` match substantial distinctive bodies in [GStack at b65a464](https://github.com/garrytan/gstack/tree/b65a464d37e564a0623e6358d2d7a3080b386647), the last upstream snapshot before that import. This identifies the source family, not the exact original import revision. Preserve the adaptations documented in [the synchronization record](./upstream-followup-2026-09-16.md).

## Other Provenance Records

- The nine tstack skills are distributed from [Coding Engineer Skills 0.5.1 at `03fe59c`](https://github.com/cogine-ai/marketplace/tree/03fe59c5d42bba98fa747c50a7298a3b23b53f5d/plugins/coding-engineer-skills), with upstream provenance in that bundle's third-party notices. Maintain the skills in Marketplace and refresh these standalone copies from a reviewed revision. The standalone `babysit-pr` uses the unqualified `leaving-pr-comments` name so it can find the sibling skill without the Marketplace plugin. All other skill text and Codex invocation metadata match the pinned bundle. Each copy includes Theo Browne's MIT notice.

- `gh-issue-priority-handoff`, `investigate`, `peer-review`, and `slow-is-fast` were copied from local development skills; their original source and redistribution history remain unverified.
- `founder-office-hours`, `backlog-ready-spec`, `ai-app-security-audit`, `qa-only`, `devex-review`, and `plan-devex-review` are Cogine-authored adaptations informed by selected GStack workflows, not direct copies. Retain GStack attribution in `THIRD_PARTY_NOTICES.md`.
- `clawpacker` is intentionally a thin entrypoint skill that delegates to the canonical `cogine-ai/clawpack` repository for current command instructions.
- `npm-release-pipeline` is a locally authored generic npm-release workflow skill and should be reviewed as Cogine-authored material before publication.
- `vesper-cli` is Cogine-authored usage guidance for the Vesper CLI, published here with the owner's authorization. It contains no CLI/server source, credentials, production configuration, or business logs. This repository's license covers the Skill text, not the separately distributed `@zenyangzzz/vesper` package, whose license remains independent.
- `local-ultra-review` is Cogine-authored material also published as the standalone `cogine-ai/local-ultra-review` skill repository.
- `loop-on-pr-review-and-fix` is Cogine-authored material also published as the standalone `cogine-ai/loop-on-pr-review-and-fix` skill repository.
- `ai-slide-templates` is Cogine-authored material derived from the `cogine-ai/ai-slide-templates` repository workflow and should stay aligned with that repository's current `AGENTS.md` and `INPUT_GUIDE.md`.
- `solus-product-master` is derived from a user-provided GPTs-era product-direction prompt and rewritten as a concise Cogine skill with separate reference material. It is archived under `archived/skills/` and no longer part of the installable public skillset.
- `xianyu-api-client-skill`, `xianyu-product-manager-skill`, and `xianyu-automation-skill` appear to be Cogine-authored Xianyu-specific workflow skills and should be reviewed as original internal material before public publication.
- `security-best-practices` ships with reference material and a bundled license file, so it needs a dedicated provenance review before publication.
- `vercel-react-best-practices` is derived from a public Vercel-authored skill and should retain attribution and compatible licensing treatment before publication.
- `supabase-postgres-best-practices` is derived from a public Supabase-authored skill and should retain attribution and compatible licensing treatment before publication.

## Before Publishing

Confirm for every included skill:

1. Original source
2. Whether the local version is substantially rewritten or copied
3. Whether the upstream source is public
4. Whether redistribution is permitted
5. Whether attribution is required in-file or at repo level

## Immediate Follow-Up

- Review the provenance of the copied engineering workflow skills and add repo-level attribution if needed.
- Keep the `clawpacker` canonical URL current and verify that the referenced raw GitHub path remains valid.
- Review `npm-release-pipeline` for any future external-source material before publication if its guidance/template sections are expanded beyond Cogine-authored content.
- Keep `ai-slide-templates` aligned with `cogine-ai/ai-slide-templates` when that repository changes its deck-building protocol, metadata fields, or preview/validation tooling.
- Review archived `solus-product-master` provenance if the original GPTs-era prompt has an identifiable external author or publication history.
- Review the three Xianyu skills for any embedded platform-specific examples, SDK fragments, or copied vendor documentation before publication and add attribution if needed.
- Review `security-best-practices` provenance, bundled references, and `LICENSE.txt` handling before publication.
- Review `vercel-react-best-practices` provenance and decide whether to keep its bundled supporting files as-is or trim them to the minimum publishable set.
- Review `supabase-postgres-best-practices` provenance and decide whether to keep its bundled support files as-is or trim them to the minimum publishable set.
- Keep the repo-level Apache-2.0 license and maintain [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md) as additional third-party skills are added.
- Run a real install test with `npx skills add https://github.com/cogine-ai/cogine-dev-skillset --skill <name>` before publishing.
