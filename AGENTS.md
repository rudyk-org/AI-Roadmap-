# Repository instructions for coding agents

## Organization rules (rudyk-org)

- Read this file, the README, applicable nested instructions and existing sources before making changes.
- Follow the assigned scope. Preserve architecture, file formats, tooling and naming unless the owner approves changes.
- Work on a dedicated branch and submit a pull request. Never push directly to the default branch, merge your own PR, bypass reviews or weaken protections.
- Keep changes focused. Avoid unrelated refactors, destructive Git operations, force pushes, history rewrites and unrequested upgrades.
- Preserve CODEOWNERS and CI/security settings. Changes to ownership, automation permissions, deployment, secrets or access policies require explicit owner approval.
- Never disclose or commit secrets, tokens, private credentials or unnecessary personal data. Do not publish private repository content to external services.
- Distinguish confirmed facts, assumptions, proposals and open decisions. Do not invent requirements, test results, references or approval.
- Run relevant checks when tools are available. Report actual commands, results, failures, skipped checks and limitations.
- Explain the change, rationale, risks and remaining work in the PR. Do not silently expand scope into another repository.
- Do not deploy, publish releases, create release tags, order parts or trigger manufacturing without explicit authorization.

### Commit conventions

- Use Conventional Commits for every commit subject and PR title: `type(scope): description`. Scope is optional; use `!` before the colon for breaking changes.
- Allowed types: build, chore, ci, docs, feat, fix, perf, refactor, revert, style, test. Use lowercase types/scopes and a meaningful, concise description. Add context in the body and breaking-change details when applicable.
- Enable the repository hook with `git config --local core.hooksPath .githooks` when working in a local clone. Do not use `--no-verify` to bypass it. API-created commits must follow the same format.
- Prefer squash merges with a conventional PR title; if creating a merge commit, give it a conventional subject. Do not rewrite shared history without permission.
- The `conventional-commits` CI job checks every commit introduced by the PR and the PR title. Never weaken or bypass the check; report failures to the owner.

## Project-specific rules

Replace this section when initializing a repository. Document its purpose, source of truth, architecture, tooling, build/validation commands, constraints, release process and relevant safety requirements. Preserve the organization rules above.
