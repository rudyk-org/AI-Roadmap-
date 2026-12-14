# AI Software Engineering Roadmap

Public learning plan for a Senior Backend Engineer moving toward AI Software Engineering and agentic systems.

- [Interactive roadmap](index.html) — 7 learning stages, 3 Hugging Face certificate goals, 17 acceptance checklist items, and learning materials.
- RUDYK.DEV Brand System v1.0.0 (proposed).

## Getting started

Download `index.html` and open it in a JavaScript-enabled browser, or clone the repository and serve it locally:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open http://127.0.0.1:8000. No installation, account, API key or external frontend dependency is required. GitHub's file viewer displays source rather than running the page. Some mobile file previews do not execute JavaScript.

Checklist progress is stored in the browser's localStorage, separately for each origin/browser/device. There is no server-side or cross-device synchronization. Browser data removal clears progress. If storage is blocked, the page still works for the current session. Use the print button and the browser's Save as PDF option for an A4 print-oriented copy; no PDF binary is committed.

## GitHub Pages

The page can be served from the repository root using GitHub Pages. The HTML includes a robots `noindex, nofollow, noarchive` meta directive. Do not block the page in robots.txt: compliant crawlers need to read the directive. This is not access control, and it does not prevent indexing of the GitHub repository itself.

## Scope

TypeScript-first, 27.5 hours estimated for the core track, with overlapping Hugging Face learning. WIP = 2, no paid APIs required. The capstone is a read-only repository auditor, not a new SaaS or production deployment.

## Validation

Check the page on mobile and desktop, toggle criteria, reload to check persistence, filter completed stages, expand/collapse stages and inspect the A4 print preview. Confirm resource availability before studying. The conventional-commits CI job validates PR titles and all commits introduced by a PR; an administrator must configure it as a required status check if desired. No CI or security configuration changes are included here.

### Git setup

```sh
git config --local core.hooksPath .githooks
```

This requires Git and a POSIX shell with grep and sed. If another hook manager is already configured, integrate the validator rather than replacing it.

## Versioning and contributing

Draft v0.1.1. The document ID is unregistered. Keep roadmap content current; make changes through PRs using Conventional Commits. Follow [AGENTS.md](AGENTS.md). No releases or public deployment without owner approval.
