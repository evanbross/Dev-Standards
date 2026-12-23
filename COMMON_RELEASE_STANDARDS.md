<!--
  Copyright (c) 2026 ZombieTech LLC. All rights reserved.

  SPDX-License-Identifier: PolyForm-Strict-1.0.0
  See LICENSE in the project root for the full terms.

  Licensing inquiries: license@zombietech.biz
-->

# Common Release and Dependency Standards

Part of the common standards. `COMMON_CODING_STANDARDS.md` says when to read this file.

---

## Always Bump the Version Before Handing Over a New Build

Any project that ships a versioned, installable artifact — a browser extension
(`manifest.json`), an npm/PyPI package, a desktop app build, a mobile app — must have
its version number bumped before telling the user to reload, reinstall, or redownload
it. Never hand over install/reload instructions for a change that didn't also bump the
version field.

**How to apply:**
- Before telling the user to reload/reinstall/redownload, check whether the version
  field changed in the same diff; if it didn't, bump it first.
- Match the bump granularity already established in that project (e.g. patch for a bug
  fix, minor for a new capability) — check recent commit history for the pattern
  instead of guessing.
- Bump it in the same commit as the behavior change when that commit hasn't been pushed
  yet; otherwise a small follow-up commit is fine, but the bump must exist before the
  user is told to install the new version.

**Why:** the version number is the only cheap, visible way to confirm after
reinstalling that the new code actually took effect. Without a bump, "reload the
extension" and "it still says 1.38.2" are indistinguishable from the fix never having
shipped — the user has no way to tell a stale cached build from a successfully updated
one just by looking.

---

## Dependency Tracking

When a new third-party package (or package extra) is first imported in a project, verify it is listed in the project's dependency manifest and add it if missing:

- **Python**: `requirements.txt`, `pyproject.toml [project.dependencies]`, or both. Check extras too — `pydantic[email]` and `pydantic` are not the same entry.
- **Node**: `package.json` `dependencies` (runtime) or `devDependencies` (tooling/test-only). Do not add runtime packages under `devDependencies`.
- **Dev-only packages**: keep in a separate manifest (`requirements-dev.txt`, `devDependencies`) so they do not bloat production installs.

**Scheduled advisory scans, not just on-change ones.** Run a locked-dependency audit
(`uv audit --locked`, `npm audit`, etc.) on a recurring schedule in addition to any
change-triggered run — a new advisory can be published against a dependency nobody
touched. When triaging results:

- Record whether each finding is reachable from a runtime path or only from dev/tooling
  code — a vulnerable formatter used only at commit time is not the same risk as a
  vulnerable TLS library in the request path.
- Distinguish a scanner failure (tool crashed, couldn't reach the advisory feed, hit a
  rate limit) from a clean "no advisories found" result. A CI job that treats both as
  "pass" hides outages in the audit tooling itself, not just in the dependencies.
- Any advisory deliberately left unresolved (no compatible fix yet, low reachability,
  etc.) must be recorded with an owner and a review date — not silently dropped via
  `allow_failure` with nothing tracking it.

Local path dependencies, vendored packages, and container base images carry the same
supply-chain risk as registry packages but don't show up in a manifest scan — see
`INFRASTRUCTURE_STANDARDS.md` § Dependency and Image Provenance for how to track those.
