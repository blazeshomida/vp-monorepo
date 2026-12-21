# Agent instructions

## Project and boundaries

A minimal Vite+ workspace starter for TypeScript packages and playground consumers. Keep shared tooling at the root, package build/test/publish behavior local to each package, and browser/demo behavior local to each playground.

- `packages/library/` owns the starter library, its source, tests, exports and package-local `vite.config.ts`.
- `playgrounds/vanilla/` owns a minimal browser consumer of `@scope/library` through its workspace dependency. Verify consumption rather than bypassing public exports.
- Root config owns shared tooling and orchestration; do not move package-specific behavior there unless it genuinely applies to the workspace.
- Each package/playground owns its local `#/* -> ./src/*` alias. No root alias. Browser types belong in playground-local config.
- `tooling/` owns shared formatting, linting, task and pattern configuration.
- `.github/` owns CI, release, PR and issue templates; `.changeset/` owns versioning and release intent.

Keep existing package exports and generated declaration contracts intentional. Use named public types and explicit runtime boundaries. Preserve private starter package status and existing metadata; publication requires an intentional project conversion and authorized release.

## Shared guidance

Read relevant entrypoints and references from [Skills at the reviewed revision](https://github.com/blazeshomida/skills/tree/fd5b3a903756d6b0b769b248ded59d2a6dff287a/skills). Each entrypoint is `skills/<name>/SKILL.md`. For ChatGPT and other connector-based agents, direct reading is sufficient familiarization; filesystem agents can read the same source or use verified installed copies. No installer or new dependency is required.

| Task                                 | Relevant skills                                 |
| ------------------------------------ | ----------------------------------------------- |
| Planning and decisions               | grilling, linear-planning                       |
| Architecture, interfaces and naming  | software-design                                 |
| Runtime, types and correctness       | javascript, typescript, code-safety             |
| Contracts, comments and JSDoc        | code-documentation                              |
| Behavior changes, defects and review | testing, refactoring, debugging, code-review    |
| Tooling, dependencies and CI         | project-setup, dependency-management, ci-cd     |
| Git, worktrees, review and release   | git-commit, git-worktree, pull-request, release |

Skills is the canonical reusable reference for the [reference-policy scope](https://github.com/blazeshomida/skills-private/blob/1268008a2dbf7adb23b33672825ab3c1d9b71afe/docs/migration/2026-12-14-authority-transition.md) approved on December 14, 2026. The pinned document records the reviewed proposal; the owner subsequently approved its first sixteen dispositions. Local requirements, explicit exceptions, existing release engines and actual verification/authorization gates retain precedence. Do not introduce or change commit parsers, release automation or publication behavior merely to adopt reference guidance. If shared guidance is unavailable, follow the local essentials and report material gaps. Reference reading is familiarization, not proof of native activation or improved agent behavior. Keep private resources within authorized access.

## Local engineering rules

- Group code into cohesive verticals, with `index.ts` public boundaries and `_`-prefixed private files/directories. Do not import another vertical's private implementation. Keep types/tests near their owner. Require at least two real callers sharing a contract and reason to change before extracting shared code; similar syntax alone is insufficient. Prefer meaningful ownership and names over dumping grounds.
- Preserve strict TypeScript and additional checks in `tsconfig.base.json`, including `verbatimModuleSyntax` and ES2022. Do not add DOM, JSX or browser globals to the base configuration.
- Do not use `any`, broad assertions or weakened checks to bypass type failures. Correct source types; validate/narrow boundaries. Prefer interfaces for object contracts, named public types, and explicit public signatures.
- Preserve the compatible Vite+/core/Vitest group and declared package manager. Generated `resolveDepSubpath` and `clearMocks` compatibility settings were removed after package, test and downstream verification; these dependency-free fixtures do not need them. Reevaluate future exceptions against actual dependencies and tests. Do not introduce overlapping tooling incidentally.
- Preserve generated-file ownership and `tooling/patterns.ts` exclusions; update inputs/outputs together when adding generated files or caches. Do not edit or commit generated output unless explicitly required. Keep formatting uncached.
- Preserve user changes, avoid unrelated work and report already-fixed or unreproduced issues. Do not expose credentials or private environment files.

## Worktree and Git workflow

Use sibling worktrees at `{repo}.worktrees/{slugified-branch}` (replace branch-name slashes with hyphens). Keep the main checkout at the repository root; verify ownership and active paths before editing or changing Git state. Never nest worktrees inside the main checkout.

Use scoped titles `tag(scope): gitmoji title`, intent-matched bullets for substantive bodies and meaningful commits within cohesive PRs. Follow the accepted Skills commit/PR reference rules and explicit local overrides. Prefer rebase integration. Do not commit, push, merge, rewrite history or clean up branches/worktrees without applicable authorization. Report actual results, risks and pending checks. Keep documentation commits after implementation unless needed to guide it.

## Commands and verification

Use existing root package scripts through `vpr` (`vp run`).

| Task                   | Command             |
| ---------------------- | ------------------- |
| Format                 | `vpr fmt`           |
| Lint                   | `vpr lint`          |
| Check                  | `vpr check`         |
| Test                   | `vpr test`          |
| Pack                   | `vpr pack`          |
| Library development    | `vpr dev:library`   |
| Playground development | `vpr dev:vanilla`   |
| Playground build       | `vpr build:vanilla` |
| Full readiness         | `vpr ready`         |

Most changes require `vpr fmt` then `vpr ready`. For package-only behavior, run `vpr test` and `vpr pack`; for playground-only behavior use `vpr build:vanilla`; for formatting-only changes run `vpr fmt`. Run broader applicable checks at integration boundaries. The Ready workflow uses `vp run ready` on Node 24; preserve its existing task/cache ownership. Report exact commands and results; skipped or blocked checks are not passes.

## Release boundaries

Changesets remains the authoritative version calculator and changelog owner. Preserve `.changeset/config.json`, existing version/release scripts and `changesets/action` workflow. Use `vpr changeset` for applicable user-facing package changes, `vpr version` only for authorized versioning, and never invoke `vpr release` as a verification step: it runs readiness and publishes.

Preserve package-scoped declarations and dependency impact; the private root and playground are not publish targets. Do not add a competing history-driven version calculator, release-title parser or changelog generator. Keep trusted publishing/OIDC as the intended mechanism; verify registry trust before actual publication. Do not add `NPM_TOKEN` unless the owner intentionally switches mechanisms. Existing workflow permissions/configuration are unchanged by this migration; never trigger publication merely to verify instructions.

Report actual checks, reviewed revision, remaining limitations and any required follow-up.
