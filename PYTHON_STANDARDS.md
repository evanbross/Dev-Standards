<!--
  Copyright (c) 2026 ZombieTech LLC. All rights reserved.

  SPDX-License-Identifier: PolyForm-Strict-1.0.0
  See LICENSE in the project root for the full terms.

  Licensing inquiries: license@zombietech.biz
-->

# Python Coding Standards

Rules for all Python projects. Read `COMMON_CODING_STANDARDS.md` first.

---

## Style

- Always use type hints on function signatures and class attributes — see **Type Hints**
  below for what that requires in full.
- Prefer OOP over procedural/functional style — use classes to encapsulate related state and behavior.
- Follow PEP 8: `snake_case` functions/variables, `PascalCase` classes, `UPPER_CASE` constants.
- Write clear, self-documenting code; add comments only where the logic is non-obvious.

---

## Type Hints

Treat Python as a statically typed language. The goal is the same early error detection
a compiler gives: a wrong attribute name, a `None` that reaches a method call, or a
mismatched argument is caught by the type checker before the code runs, not by a
traceback in production. Annotations the checker never verifies, or that are too loose
to reject anything, give none of that.

**What must be annotated**
- Every parameter and every return type of every function and method, including
  `-> None`. An omitted return annotation makes the result `Any`-like to every caller.
- Every class attribute, dataclass/Pydantic field, and module-level constant whose type
  isn't obvious from a literal.
- Local variables only when inference can't work it out (e.g. an empty `[]` or `{}` that
  is filled later: `rows: list[JobRow] = []`).

**Be specific; no escape hatches**
- No bare `Any`. It switches the checker off for every value that touches it. If a
  third-party library is genuinely untyped, confine `Any` to the one line at that
  boundary, add a comment saying why, and convert to a concrete type right away.
- No bare `dict`, `list`, `tuple`, `set`, or `Callable`. Parameterize them
  (`dict[str, int]`, `Callable[[str], bool]`).
- No `# type: ignore` without a specific rule and a reason
  (`# pyright: ignore[reportArgumentType]  # lib stub is wrong`). Fix the type error
  instead of suppressing it whenever you can. This is the Python counterpart of the
  "no `@ts-ignore`" rule in `JAVASCRIPT_TYPESCRIPT_STANDARDS.md`.
- `typing.cast` is only for a fact the checker cannot know (e.g. after a runtime check
  the checker doesn't understand). Never use it to silence a mismatch.

**Prefer structured types over loose dicts**
- Data that has a known shape is a `dataclass` (internal), a `TypedDict` (when it must
  stay a dict, e.g. JSON passthrough), or a Pydantic model (at a system boundary). Don't
  pass `dict[str, Any]` around and read keys by string — a typo in the key is invisible
  to the checker and a `KeyError` at runtime.
- Use `Enum` or `Literal[...]` for closed sets of values instead of bare `str`. (Where
  the authoritative set lives in the database, follow **Single Source of Truth** in
  `COMMON_CODING_STANDARDS.md` rather than duplicating it as a `Literal`.)
- Use `Protocol` for "anything with these methods" instead of `Any` or a concrete class
  you don't really need.

**Optional values**
- Write `X | None`, never `Optional[X]`, and narrow it (`if x is None: ...`) before use.
  Handling `None` explicitly at the point it can occur is the largest class of runtime
  errors the checker removes — don't defeat it with `assert x` or `cast` just to quiet it
  unless the invariant really is guaranteed.

**Modern syntax (Python 3.10+)**
- Built-in generics (`list[str]`, `dict[str, int]`), not `typing.List` / `typing.Dict`.
- `X | Y` unions, not `typing.Union`.
- `Self`, `TypeAlias`/`type X = ...`, `override`, and `Final` where they apply.

**The checker is part of the build**
- Run a static type checker (pyright or mypy — whichever the project configures) and keep
  it at zero errors. A type error is a failing check, not a warning to read past.
- New code should be written to pass in at least the checker's `standard` mode; don't
  add new code that would only pass in `off` or a looser mode than the project uses.
- Wire the checker into both the local pre-push gate and CI so it can't regress silently.
- Re-run it after a refactor that moves or renames types. It, not the test suite, is what
  finds a call site that still passes the old shape.
- A checker only helps in files it covers: when adding a new top-level package or
  directory, add it to the checker's `include` list.

**Why:** annotations the checker enforces turn a whole category of runtime failures —
wrong field names, unhandled `None`, wrong argument shapes after a refactor — into
errors found in seconds at the editor or CI, instead of by a user hitting that code
path. Loose hints (`Any`, bare `dict`, unchecked ignores) look like coverage but provide
none.

---

## Imports

All imports go at the top of the file — never inside a function or route handler.
The only exception is a genuinely optional dependency guarded by `try/except ImportError`
where the code degrades gracefully without it.

Never use `__import__()` — always add a normal import at the top of the file.
A dynamic import inside an expression is a sign something went wrong; stop and restructure.

All imports must be used. Remove any import that is not referenced in the file body.

Never import a name that begins with `_` from another module. The leading underscore
signals that the name is private to its defining module — importing it from outside
bypasses that boundary and creates an invisible dependency. If you find yourself needing
to write `from some_module import _helper`, the fix is one of:

- Remove the underscore to make it public (if it genuinely belongs to the module's API).
- Move it to a shared utility module imported by both callers.

---

## Name Shadowing

Never reuse a name that is already bound in an enclosing scope — function parameters,
outer variables, imported names, loop variables, comprehension variables, `with` targets,
`except` clause variables, and nested functions alike. Pick a distinct name; silently
overwriting an outer binding is a latent bug regardless of whether the outer value is
still needed.

---

## Datetime

All internal timestamps and dates must be in UTC. Never use local-time sources.

| Wrong | Right |
|-------|-------|
| `datetime.utcnow()` | `datetime.now(UTC)` |
| `date.today()` | `datetime.now(UTC).date()` |
| `CURRENT_DATE` (PostgreSQL) | `(NOW() AT TIME ZONE 'UTC')::date` |

`datetime.utcnow()` is deprecated in Python 3.12 and emits `DeprecationWarning`.
`date.today()` and PostgreSQL's `CURRENT_DATE` return values in the process/server's
local timezone; near midnight in a non-UTC environment they may produce the wrong date.

`UTC` is available from the stdlib — no third-party import needed:

```python
from datetime import datetime, UTC
ts = datetime.now(UTC).isoformat(timespec="seconds")
today = datetime.now(UTC).date()
```

---

## Data Validation with Pydantic

Use Pydantic models to validate any data crossing a system boundary — API request/response
bodies, config/environment loading, and external API responses — instead of hand-rolled
dict checks (`if "field" not in data: ...`) or manual type coercion.

- Define a `BaseModel` per external data shape, with type-hinted fields — this is the same
  discipline as the type-hints rule above, just enforced at runtime instead of only by the
  type checker.
- Prefer Pydantic's validators (`field_validator`, `model_validator`) over ad hoc post-parse
  checks scattered through route/service code.
- In FastAPI projects this is already required by `FASTAPI_STANDARDS.md` (request bodies as
  typed models, `response_model` on every route). In Flask or plain-Python projects, validate
  manually at the top of the route handler / entry point: parse the raw dict into a Pydantic
  model, catch `pydantic.ValidationError`, and turn it into a sanitized 400-style response
  before the raw data reaches business logic — never let a `ValidationError` escape to a
  generic exception handler that might leak field internals.
- Prefer `pydantic-settings` (`BaseSettings`) over manual `os.environ.get()` calls scattered
  across a config module — it gives typed, validated, single-source-of-truth environment
  config instead of re-parsing and re-validating env vars ad hoc at each call site.
- Don't use Pydantic to re-validate internal-only data that never crosses a boundary (e.g.
  values already produced by your own ORM query). That's redundant defensive coding for
  input that can't be malformed — reserve it for actual boundaries: incoming requests,
  config/env, and third-party API responses.

---

## Exception Handling

`except Exception` is only acceptable at the outermost boundary of a request handler or
background worker thread, where the alternative is crashing the entire process. In all
other locations, catch the specific exception types you expect. Network fetch code should
catch `(urllib.error.URLError, TimeoutError, socket.error, json.JSONDecodeError, ValueError)`
— not bare `Exception` — so that programmer errors (`TypeError`, `AttributeError`,
`KeyError`) fail loudly and appear in logs with a traceback.

---

## Outbound Network Requests — SSRF Protection

Any server-side code that fetches a URL that is caller-supplied, configured, imported, or
derived from external content (email bodies, scraped HTML, webhook payloads) must validate
the resolved destination before connecting, and again on every redirect hop. Checking the
URL string alone is not enough — DNS can resolve an innocuous-looking hostname to a
loopback, private, link-local (including the `169.254.169.254` cloud metadata address),
multicast, or reserved address, and `urlopen`'s default redirect handling does not
re-validate the `Location` header before following it.

- Resolve the hostname (`socket.getaddrinfo`) and check every returned address with
  `ipaddress.ip_address(...).is_private / is_loopback / is_link_local / is_multicast /
  is_reserved / is_unspecified` before connecting.
- Subclass `urllib.request.HTTPRedirectHandler` (or the equivalent in your HTTP client) to
  re-run the same check on `newurl` before following a redirect.
- Default-deny internal ranges. If one call site has a legitimate reason to reach a local
  service (e.g. testing a locally-running Ollama/LLM endpoint), give that call site an
  explicit, narrow opt-in (e.g. an `allow_loopback` parameter) rather than weakening the
  check for every fetch in the codebase.

---

## Service Layer Exception Handling — Log and Re-raise

Service and repository methods that call external infrastructure (APIs, databases, file
systems) should catch the expected infrastructure exception, log diagnostic context, and
re-raise. They must not swallow the exception or decide the HTTP response code — that
belongs to the route handler.

```python
# In a service/repository method:
try:
    result = external_client.call(...)
except SomeInfrastructureError as exc:
    logger.warning("Context about what was being attempted: %s", exc)
    raise  # re-raise unchanged; route handler decides the response

# In the route handler:
try:
    data = service.do_thing()
except NotAuthenticatedError:
    return jsonify({"error": "Not authenticated"}), 401
except SomeInfrastructureError:
    return jsonify({"error": "External service error"}), 502
except Exception as exc:
    logger.warning("Unexpected error: %s", exc)
    return jsonify({"error": "Unexpected error"}), 500
```

Never return raw `str(exc)` to the client from a generic handler — it may expose
connection strings, internal paths, or other implementation details. Log the full
exception server-side and return a sanitized message.

---

## Stub Implementations

Never use bare `pass` for stub implementations — always use
`raise NotImplementedError("not yet implemented")` instead. A stub that raises fails
loudly the moment it is hit; a `pass` silently does nothing and can go undetected for a
long time. The only acceptable use of `pass` is in genuinely empty blocks (e.g.
`except SomeError: pass` where swallowing is intentional).

---

## Dead Code

No dead code branches — `if False:`, `if True:`, unreachable arms, commented-out
alternatives. If the right approach is unclear, pick one and commit to it.

---

## Business Logic Layering

Routers and request handlers validate input and return responses. Business logic lives in
service or domain classes. Raw queries never appear in routers — they go through
repositories or services. This is a concrete application of the separation of concerns
principle and is what makes individual layers independently testable.

---

## Circular Imports — Never Import from the Entry Point

Never import shared infrastructure (rate limiters, DB sessions, config, app state) from
the application entry point (`main.py`, `app.py`, etc.) inside a router or sub-module.
The entry point imports all routers, so a router that imports back from it creates a
circular dependency that crashes startup. Shared infrastructure belongs in a `core/` or
`config/` module imported by both the entry point and the routers.

---

## New Shared Helpers Must Fit the Existing Import Graph

Before adding a new function to an existing shared module (e.g. `backend/utils.py`), check
what that module already imports. If two or more call sites that need the new function are
themselves imported *by* that shared module, putting the function there creates a cycle
(shared module → call site → shared module). Give the new function its own leaf module
(no imports from other project modules) instead, and have the shared module and the call
sites both import from it.

---

## SELECT-then-Write Race Conditions

Any pattern that reads rows in one statement and writes to those same rows in a
*separate* statement is racy under concurrent access — this applies equally to
SELECT-then-INSERT upserts and SELECT-then-UPDATE claim/dequeue patterns (e.g. a worker
or HTTP handler picking up "pending" rows). Two concurrent callers can both read the same
rows before either write commits, then act on the same data. This reproduces routinely on
any endpoint or worker loop reachable from overlapping requests (a threaded HTTP server,
multiple Celery workers, a polling loop plus a webhook).

**Upsert (SELECT-then-INSERT):** attempt the INSERT and handle the uniqueness error
instead of checking existence first:

```python
try:
    session.add(new_obj)
    await session.flush()
except IntegrityError:
    await session.rollback()
    existing = await session.get(Model, pk)
```

**Claim/dequeue (SELECT-then-UPDATE):** never split "find candidate rows" from "mark
them claimed" into two statements. Make the claim itself atomic in a single statement:

```python
# Postgres — atomic claim in one round trip, safe under concurrent callers:
cur = conn.execute(
    """
    UPDATE task_queue
    SET status = 'processing', updated_at = %s
    WHERE id IN (
        SELECT id FROM task_queue
        WHERE status = 'pending'
        ORDER BY created_at
        LIMIT %s
        FOR UPDATE SKIP LOCKED
    )
    RETURNING id, url, purpose
    """,
    (now, limit),
)
claimed_rows = cur.fetchall()
```

`FOR UPDATE SKIP LOCKED` inside the subquery lets concurrent callers each lock and claim
a disjoint set of rows in one statement — no caller sees a row another has already
claimed, and none block on each other. A plain `SELECT` followed by a separate
`UPDATE ... WHERE id IN (...)` doesn't have this property, even inside a transaction,
unless the SELECT itself takes the row lock.

Being inside a transaction or "usually" completing fast does not make a
read-candidates-then-write path race-free; check this pattern in any handler reachable
from more than one thread, process, or worker.

---

## Consistent Validation Normalization

If one field in a Pydantic model (or any validation layer) normalizes its input
(e.g. uppercasing, stripping whitespace, lowercasing an enum value), apply the same
normalization to all similar fields in the same schema. Asymmetric validators are silent
footguns — a value stored in one canonical form will fail equality checks against the
same value stored in another form.

---

## SQL Column-Name Allowlisting

Any repository method that builds a SQL statement by interpolating `dict.keys()` into the
identifier position must validate those keys against a class-level allowlist before
building the statement. Values are always parameterized; identifiers are always allowlisted.

```python
_ALLOWED_COLUMNS: frozenset[str] = frozenset({"title", "company", "url"})

def insert(self, row: dict) -> int:
    unknown = row.keys() - self._ALLOWED_COLUMNS
    if unknown:
        raise ValueError(f"Unknown columns: {unknown}")
    cols = ", ".join(row.keys())
    placeholders = ", ".join("?" * len(row))
    ...
```

---

## Repository Transaction Discipline

Repository methods must **not** call `commit()` themselves. Committing belongs in the
route or service layer so that multi-step writes are a single atomic transaction:

```python
# In a route handler:
repos["jobs"].insert(job_data)
repos["stages"].insert(stage_data)
repos["conn"].commit()   # one commit covers both writes
```

If the second write fails, the first is not yet committed and the connection can be rolled
back.

---

## Connection Lifetime vs. Slow External Work

Never hold a pooled DB connection open across slow external I/O (AI calls, HTTP fetches,
scraping). Load, release, do the slow work, reopen for writes.

**Why:** pooled connections are limited; a slow external call holding one for 30-60s can
exhaust the pool under any overlapping request or background task.

**How to apply:** if `with get_repos()` (or equivalent) wraps a call to an AI provider,
`requests`/`httpx`, or another network client, split it into read → release → external
work → reopen-for-write.

---

## File Handles

Always use a `with` block for file handles, including third-party objects that support
the context manager protocol (e.g. `fitz.open(path)` for PyMuPDF). Never pair
`.open()` + `.close()` manually — an exception between them leaks the handle.

---

## Downstream Resource Creation

When writing a registration or creation flow, explicitly account for all downstream
resource creation. If the architecture requires related rows in other tables when a new
entity is created, create them in the same transaction or raise `NotImplementedError`
with a clear comment if intentionally deferred. Never silently omit them.
