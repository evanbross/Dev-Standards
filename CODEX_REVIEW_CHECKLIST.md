<!--
  Copyright (c) 2026 ZombieTech LLC. All rights reserved.

  SPDX-License-Identifier: PolyForm-Strict-1.0.0
  See LICENSE in the project root for the full terms.

  Licensing inquiries: license@zombietech.biz
-->

# Codex Review Checklist

Read this before the final response after code edits, when doing a review, or when
changing tests, imports, env config, dependencies, generated files, CI, or project
structure. This file preserves Codex-specific lessons from prior generated-output reviews.

## Review Triggers

Load this checklist when any of these are true:

- Code, tests, config, dependency manifests, env files, or generated files changed.
- The task involved debugging failed Codex output.
- The task involved imports, package layout, route wiring, model fields, or API contracts.
- The final answer will say something was tested or verified.
- The task is a **read-only code review or dependency/advisory audit** — no files changed,
  but the output will be treated as a verified assessment of the codebase.

## General Behavior Rules

The canonical, stable-numbered `G`-rule table is `CODEX_SESSION_RULES.md` § Required
Behavior (`G0`–`G6`). Read it there — this file does not redefine the `G`-prefixed rules,
so a rule number never means two different things depending on which file you're looking
at. The `B`/`F`/`M`/`I`/`C` checks below are specific to this checklist and cover
different failure points.

## Python Backend Checks (Flask & FastAPI)

These apply to any Python backend, framework-agnostic. Full rules live in
`PYTHON_STANDARDS.md`, `TESTING_STANDARDS.md`, and `COMMON_CODING_STANDARDS.md` — check
these Codex-prone failure points against them before finishing:

| # | Rule | Full rule |
|---|---|---|
| B3 | pytest only — no `unittest.TestCase` / `unittest.main()`. | `TESTING_STANDARDS.md` § Test Framework |
| B4 | UTC only — no `date.today()` / `datetime.utcnow()`. Check every date/timestamp written to the DB or embedded in a generated ID. | `PYTHON_STANDARDS.md` § Datetime |
| B5 | Never return `str(exc)` to an API client. | `PYTHON_STANDARDS.md` § Service Layer Exception Handling |
| B6 | `except Exception` only at the outermost handler/worker boundary. | `PYTHON_STANDARDS.md` § Exception Handling |
| B7 | For every new/changed SQL path, verify identifiers against the authoritative schema/view/function definition and execute it in a real-database integration test. Mocked route/service tests, lint, and compilation do not validate SQL contracts. | `COMMON_CODING_STANDARDS.md` § Verify Every Cross-Boundary Contract at Its Owning Layer; `TESTING_STANDARDS.md` § New or Changed Queries Must Execute Against the Real Schema |

## FastAPI / SQLAlchemy-Only Backend Checks

These only apply to projects that actually use FastAPI and/or SQLAlchemy — skip them for
a Flask project with no SQLAlchemy models (e.g. a repository pattern over raw SQL). Full
rules live in `FASTAPI_STANDARDS.md`:

| # | Rule | Full rule |
|---|---|---|
| B1 | Async stays async throughout — no sync blocking calls inside async routes. | `FASTAPI_STANDARDS.md` § Async Throughout |
| B2 | Never access model attributes not defined in the model. | `FASTAPI_STANDARDS.md` § Never Access Undefined Model Attributes |

## TypeScript / React Web Checks

These rules apply to projects using React and TypeScript. If the project uses a
monorepo layout (e.g. `apps/web`) or import aliases (`@/`), ensure they are correctly
configured and resolve to real files.

| # | Rule |
|---|---|
| F1 | Use the configured import aliases (e.g. `@/`) correctly instead of deep relative `../../` paths where applicable. |
| F2 | TanStack Query rules (`enabled` guard, `QueryClientProvider` placement): see `REACT_STANDARDS.md` § TanStack Query. |
| F5 | Components own UI only; data fetching belongs in custom hooks where the project uses that pattern. |
| F6 | `ApiClient` namespaces are object-literal class properties when that is the established local API shape. |
| F7 | Match TypeScript function signatures; use object params where declared. |
| F8 | Auth pages that hide the NavBar should use `min-h-screen`, not `min-h-[calc(100vh-4rem)]`. |
| F9 | After frontend refactors, grep for unused style constants, helper functions, and duplicate old local helper definitions. Vite/build output may not catch dead code or drift-prone duplication without linting. |
| F10 | After moving/removing/extracting React constants, helpers, style objects, or render functions, grep touched JSX for the moved names and related patterns such as `*Style`, `format*`, `render*`, and `*Label`; plain JavaScript Vite builds may not catch `ReferenceError` crashes in conditional render branches. |

## Mobile Checks

| # | Rule |
|---|---|
| M1 | In Expo / React Native apps, use relative imports unless the app explicitly configures an alias. |
| M2 | Verify export names against source before importing mobile components or hooks. |
| M3 | Do not `await` SecureStore in contexts that do not support async. |

## Infrastructure / CI Checks

| # | Rule |
|---|---|
| I1 | Verify the CI platform before adding pipeline config: see `INFRASTRUCTURE_STANDARDS.md` § CI Platform. |

## Codex-Specific Failure Patterns

### C1. Verify Text File Encoding After Generation

After generating plain text config, env, dependency, or manifest files, check encoding if
there is any risk the tool wrote UTF-16. Re-encode to UTF-8 before use.

Most dangerous files: `requirements.txt`, `.env*`, package manifests, CI config, and any
config parsed as plain text.

### C2. Treat Actual Code As Source Of Truth

When a plan, prompt, or memory disagrees with implementation, verify by reading the
actual endpoint, method, model, route, export, or schema definition before changing code.

### C3. Do Not Fake Imports In Tests

If imports fail because package initialization is broken, fix the real `__init__.py` or
module layout. Do not add workaround bootstraps such as `sys.modules["app.something"] = ...`
or `types.ModuleType(...)` in `conftest.py` unless the user explicitly requested a test-only shim.

### C4. Cross-Reference Env Vars Against Examples

When generating or changing `.env.example`, grep all env var references used by the app
and confirm each one appears in the example file. Check both frontend and backend env vars.

### C5. Retry Standards File Reads With Resolved Paths

If a standards file listed in `AGENTS.md` fails to read via a relative path, retry with a
resolved absolute path from the project root. Only report it missing if both attempts fail.
This guards against sandbox path translation issues around paths such as `../Dev-Standards/...`.

### C6. Build a Contract Verification Matrix

Before finalizing, list each cross-boundary contract introduced or changed by the diff
(database, HTTP, imports/exports, serialization, files/env/CLI, queues/webhooks, or
third-party APIs). For each one, confirm both:

1. the consumer was checked against the authoritative producer/definition; and
2. verification exercised the real boundary at a layer capable of rejecting a wrong
   name, type, shape, method, or semantic assumption.

Do not count a mock that replaces the producer as contract verification. If a mismatch
was found during the task, grep for the same assumption and audit sibling consumers,
including pre-existing ones; document any remediation that must be deferred.

### C7. Check Failure Ordering and Side-Effect Uncertainty

For any code path with more than one async/network call that can be in flight for the
same key, or a DB write followed by a separate external side effect (email, third-party
API), confirm there is a test for the out-of-order/failure-between-the-two case, not just
the happy path. See `TESTING_STANDARDS.md` § Failure Ordering and Uncertain Delivery.

## Known Codex Risk Patterns

| Risk | What to check |
|---|---|
| Sandbox overconfidence | Code marked tested only ran in the sandbox. Verify imports, paths, env vars, and command context against the actual project. |
| Dependency drift | Packages installed in the sandbox may differ from manifests. Check `pyproject.toml`, `requirements.txt`, `package.json`, or lockfiles. |
| Path assumptions | Look for hardcoded absolute paths or relative paths that only work from Codex's working directory. |
| Intermediate artifacts | Remove scratch files, commented-out attempts, dead code, and TODO stubs. |
| Test environment bleed | Tests must not pass only because Codex seeded a sandbox DB. They should work against a fresh schema and fixtures. |
| File encoding | Verify generated text files are UTF-8 where relevant, especially dependency and config files. |
| Import workarounds | Search for fake modules or `sys.modules` injection added to avoid fixing real imports. |
| Env var drift | Cross-check new env vars against examples and docs. |
| Contract bypass | A mocked producer can make the consumer test pass while the real database/API/module/file contract is invalid. Require one boundary-capable test per changed contract. |

## Comparison Notes From Prior Reviews

| Dimension | Codex | Gemini |
|---|---|---|
| Missing files | Rare | Common |
| Logic bugs | Low | High, often several per phase |
| Over-engineering | Low | High |
| Encoding/artifact issues | UTF-16 file encoding observed | None observed |
| HTTP method accuracy | Usually reads actual code | May follow plan spec instead |
| Test structure | Often well-structured fixtures | Sometimes hardcoded IDs or improper mocking |
