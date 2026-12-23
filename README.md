<!--
  Copyright (c) 2026 ZombieTech LLC. All rights reserved.

  SPDX-License-Identifier: PolyForm-Strict-1.0.0
  See LICENSE in the project root for the full terms.

  Licensing inquiries: license@zombietech.biz
-->

# Dev Standards

The engineering rulebook my AI coding agents (Claude Code, Codex, Gemini, Qwen) work
under, shared by all of my projects.

AI agents write code quickly, but they fail in predictable ways: mocked databases that
hide broken queries, stub handlers left in place, hooks placed after an early return,
OAuth flows started from a background request, encoding damage in generated files.
Each rule here records a failure mode I've seen, written as a precise, reviewable
instruction, often with a wrong and a right example. Every project loads the rules for
its stack at the start of each session, and AI code reviews check the work against
them.

---

## How projects use it

This repo is checked out next to each project, and each project's `CLAUDE.md` (or
`AGENTS.md` for Codex) pulls in only the files for its stack:

```
@../Dev-Standards/COMMON_CODING_STANDARDS.md
@../Dev-Standards/PYTHON_STANDARDS.md
@../Dev-Standards/FLASK_STANDARDS.md
@../Dev-Standards/REACT_STANDARDS.md
@../Dev-Standards/TESTING_STANDARDS.md
```

A Python-only backend never loads React rules, so the agent's context stays focused.
[CLAUDE.md](CLAUDE.md) also has the agent check each project's includes when a session
starts and add any that are missing for the stack.

The work loop is:

1. **Write.** The agent writes code with the relevant standards loaded.
2. **Self-check.** The agent flags any violations it can see in its own changes.
3. **Review.** A second AI runs a full-project review using
   [prompts/code-review-comprehensive.prompt](prompts/code-review-comprehensive.prompt),
   and the findings are triaged into a remediation plan.
4. **Capture.** New failure modes become new rules here.

---

## What's in it

### Universal

| File | Contents |
|------|----------|
| `COMMON_CODING_STANDARDS.md` | Session startup and context health, SOLID and security, git workflow, not cutting corners, single source of truth, cross-boundary contracts, **AI attribution** (the single source of truth) |
| `COMMON_RUNTIME_STANDARDS.md` | Event-driven design, logging, auto-selected values, timeouts and retries |
| `COMMON_RELEASE_STANDARDS.md` | Version bumps, dependency tracking |
| `Headers/README.md` | File header templates and rules |

### By language / framework

| File | Contents |
|------|----------|
| `PYTHON_STANDARDS.md` | Imports, naming, datetimes, Pydantic validation, exceptions, SSRF protection, service-layer log-and-re-raise, stubs, dead code, transactions, upserts |
| `FLASK_STANDARDS.md` | Blueprint structure, `url_prefix` at registration, shared helpers, CORS vs. CSRF |
| `FASTAPI_STANDARDS.md` | OpenAPI completeness, SQLAlchemy 2.x, async rules |
| `DATABASE_STANDARDS.md` | Connection lifecycle, repository pattern, Alembic migrations, GeoAlchemy2 |
| `JAVASCRIPT_TYPESCRIPT_STANDARDS.md` | TypeScript, declaration order, checking `res.ok`, input validation |
| `REACT_STANDARDS.md` | Hook order, StrictMode side effects, timers, stale async responses, TanStack Query, React Native |
| `TESTING_STANDARDS.md` | pytest, targeted runs vs. the full suite, no mocked databases, fixtures that match real schemas, fresh-schema tests, fakes kept in sync |
| `INFRASTRUCTURE_STANDARDS.md` | Dockerfiles, CI config, plan file layout, dependency and image provenance, frozen installs |
| `GOOGLE_CODING_STANDARDS.md` | Google Workspace APIs: auth, HttpError handling, ranges, `fields`, scopes |
| `WINDOWS_STANDARDS.md` | Line endings, pywin32 services, NSSM |
| `JAVA_CODING_STANDARDS.md` | Java naming, nullability, immutability, exceptions, threads, modern idioms |

### By AI assistant

| File | Contents |
|------|----------|
| `CLAUDE.md` | Claude Code preferences: response style, session startup, proactive review, project `CLAUDE.md` propagation |
| `CODEX_SESSION_RULES.md` | Codex's always-on rules (stable `G` numbers), read at session start |
| `CODEX_REVIEW_CHECKLIST.md` | Codex's pre-hand-off checklist and observed Codex failure patterns |
| `CODEX_CODING_STANDARDS.md` | Compatibility pointer for older `AGENTS.md` profiles |
| `GEMINI_SESSION_STANDARDS.md` | Gemini behavior rules and observed failure modes |
| `QWEN_CODING_STANDARDS.md` | Qwen behavior rules |

### Supporting files

| Path | Contents |
|------|----------|
| `prompts/` | The reusable full-project code-review prompt |
| `Headers/` | Standard copyright/license file headers per language |
| `settings.json` | Shared Claude Code settings (permissions, status line) |
| `Attic/` | Retired files, kept for reference |

---

## Conventions

- **Rule numbers are stable.** Never renumber; append new rules. Review findings cite
  rules by number, so a number has to mean the same thing forever.
- **One home per rule.** Universal rules live only in `COMMON_CODING_STANDARDS.md` and the files it points to.
  AI-specific files point to them by section and never copy them. AI attribution is
  the standard example: every assistant file has a one-line pointer to it.
- **AI attribution.** Agents mark what they wrote with `# ai:` comments in the code and
  `AI-Model:` trailers in git commits, so you can always tell what an AI wrote, both
  in review and through `git blame`.

### Adding a rule
1. Add it to the file for its language, framework or concern.
2. If it's a failure mode of one particular assistant, put it in that assistant's file
   instead.
3. If it applies everywhere, put it in `COMMON_CODING_STANDARDS.md`.

### Adding an AI assistant
1. Create `<AI>_SESSION_RULES.md` with at least this boilerplate:

```markdown
# <AI Name> Coding Standards

## Standards Files — Read These First

At the start of every session, re-read this file and every standards file listed in the
project's agent config before making any changes.

## General Behavior Rules

| # | Rule |
|---|---|
| G0 | **Re-read standards at session start** — see `COMMON_CODING_STANDARDS.md`. |
| G1 | **Follow the file layout in the plan exactly** — no extra directories, no parallel implementations, no bonus files. |
| G2 | **AI attribution** (in-code `# ai:` comments and `AI-Model:` git trailers): see `COMMON_CODING_STANDARDS.md` § AI Attribution. |

## <AI>-Specific Behavior Patterns

*No failure modes observed yet. Add entries here as patterns emerge.*
```

2. Add the file to the "By AI assistant" table above.
3. Reference it in the `AGENTS.md` of each project that uses that assistant.

---

## License

Source-available under the [PolyForm Strict License 1.0.0](LICENSE). Copyright © 2026
ZombieTech LLC.
