# Project name

Describe the project's purpose and current status.

## Scope and architecture

Document the source of truth, key decisions and boundaries.

## Getting started

Document required tools, setup and usage.

### Git setup

Enable the versioned commit-message hook in each local clone:

```sh
git config --local core.hooksPath .githooks
```

This requires Git and a POSIX shell with grep and sed (available on macOS, Linux and Git Bash). If another hook manager is already configured, integrate the validator rather than silently replacing it.

## Validation

Document the applicable checks and how to run them.

The `conventional-commits` GitHub Actions job validates PR titles and all commits introduced by a PR. An administrator must configure it as a required status check on protected branches after the workflow is available. Local hooks alone are not a remote enforcement mechanism. Review workflow/hook changes through CODEOWNERS. Template updates do not automatically propagate to existing repositories.

## Versioning and releases

Document the project-specific versioning and approval policy.

## Contributing

Follow [AGENTS.md](AGENTS.md) and submit changes through pull requests. Use Conventional Commits for commit subjects and PR titles, e.g. `feat(power): add input protection circuit`. Scope is optional. Prefer squash merging with the PR title as the commit subject.
