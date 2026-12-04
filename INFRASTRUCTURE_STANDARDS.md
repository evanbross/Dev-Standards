<!--
  Copyright (c) 2026 ZombieTech LLC. All rights reserved.

  SPDX-License-Identifier: PolyForm-Strict-1.0.0
  See LICENSE in the project root for the full terms.

  Licensing inquiries: license@zombietech.biz
-->

# Infrastructure Standards

Rules for Docker, CI/CD, and deployment configuration. Read `COMMON_CODING_STANDARDS.md` first.

---

## Include All System Dependencies in Dockerfiles

Before writing a Dockerfile, identify every system-level dependency required by the
Python packages in use (e.g. `libpq-dev` for asyncpg, `gdal-bin` + `libgdal-dev` for
GeoAlchemy2, `libmagic` for python-magic). A missing system dependency causes an
`ImportError` at container startup — not at build time — making it hard to diagnose.

---

## CI Platform — Use the Correct Config File

Check which CI/CD platform the project uses before generating pipeline config:
- **GitLab**: `.gitlab-ci.yml` — uses `services:` with alias-based networking.
- **GitHub Actions**: `.github/workflows/*.yml` — uses `services:` with `localhost`-based networking.

The syntax, service networking, and trigger syntax differ significantly. Never generate
GitHub Actions config for a GitLab project or vice versa.

---

## Follow the File Layout in the Plan Exactly

Do not create additional directories, duplicate config files, or parallel implementations
beyond what the plan specifies. If the plan says `docker-compose.prod.yml` at the repo
root, create exactly that file — not also a `deploy/docker-compose.prod.yml`. Extra files
that reference each other inconsistently introduce bugs and ambiguity about which config
is authoritative.

---

## Dependency and Image Provenance

Local/path dependencies (an editable install from a sibling repo, a vendored package)
and container base images belong in the same dependency inventory as registry packages —
see `COMMON_CODING_STANDARDS.md` § Dependency Tracking. They're easy to forget because no
package-manifest scan lists them, but they carry the same supply-chain risk.

- **Pin a local path dependency's source** to a specific revision (git SHA or tag) or
  consume it as a content-addressed artifact (a built wheel, a locked digest) for
  anything that produces a release or a deployed image. A mutable path/branch reference
  means the same app commit and lockfile can produce different runtime behavior depending
  on what the sibling checkout happened to contain at build time.
- **CI and the release pipeline must resolve that local dependency the same way.** If CI
  fetches a sibling repo's default branch while the release script points at a different
  local path (or vice versa), pin both to the same mechanism — e.g. a commit SHA recorded
  alongside the app's own version — so a release build and the CI build that validated it
  are guaranteed to have used the same sibling source.
- **Document how a clean checkout obtains it.** If any dependency comes from a local
  path, a private git repository, or an internal package index rather than the public
  registry, the project's setup docs (README, `CLAUDE.md`/`AGENTS.md`, or
  `CONTRIBUTING.md`) must say explicitly how a clean checkout obtains it — which sibling
  repo to clone, at what path, with what credentials. CI config that clones the sibling
  repo as a build step is not a substitute for this: a new contributor or a local dev
  environment follows the setup docs, not the CI YAML.

---

## Lockfile Freshness Is Not the Same as a Frozen Install

uv's `--frozen` and `--locked` both skip dependency resolution and install exactly what
the lockfile says, but they differ on the one thing that matters for CI: whether a
lockfile that no longer matches the manifest (`pyproject.toml`) gets caught.

| Flag | Fails if the lockfile is out of date with the manifest? |
| --- | --- |
| `--frozen` | No — installs from the lockfile as-is, never checking it against `pyproject.toml`. |
| `--locked` | Yes — refuses to install if resolving would change the lockfile. |

A pipeline comment or job name that calls `--frozen` a freshness check, or describes it as
failing on a stale lockfile, is wrong and will hide a real drift from review — that
behavior belongs to `--locked` (or the equivalent explicit `uv lock --check`), not
`--frozen`. For npm, `npm ci` already behaves like `--locked`: it fails on a
`package.json`/`package-lock.json` mismatch, so there is no npm equivalent of uv's more
permissive `--frozen`. Pick `--locked` wherever the pipeline needs that freshness
guarantee; use `--frozen` only where resolution speed matters more than catching drift
(e.g. a job that already ran `--locked` or `uv lock --check` earlier in the same pipeline).

---

## A Bot That Commits Back to the Repo It Watches Must Exclude Its Own Commits

Any scheduled or triggered automation that decides whether to run by diffing the current
branch tip against a watermark (a `last_reviewed_sha`, a `last_run_at`), and that also
commits its own output back to that same repo (audit logs, generated reports, lockfile
snapshots), will re-trigger itself forever unless it special-cases its own commits:

1. The bot runs, finds new commits since the watermark, and does its work.
2. It commits the output and advances the watermark — but the watermark it records is
   the commit *before* its own output commit, not after.
3. The next trigger diffs the branch tip (now including the bot's own commit) against
   that watermark, sees a nonempty range, and runs again — on a diff containing nothing
   but its own previous output.

This produces an infinite chain of bot commits with no new source change behind any of
them. Before treating a commit range as "work to do," filter out commits whose changes
are confined to the bot's own output path(s), and skip the run (without advancing the
watermark past real work) when nothing else remains in the range.
