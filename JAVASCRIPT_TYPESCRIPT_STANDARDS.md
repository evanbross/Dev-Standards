<!--
  Copyright (c) 2026 ZombieTech LLC. All rights reserved.

  SPDX-License-Identifier: PolyForm-Strict-1.0.0
  See LICENSE in the project root for the full terms.

  Licensing inquiries: license@zombietech.biz
-->

# JavaScript / TypeScript Standards

Rules for all JavaScript and TypeScript code — Node scripts, browser extensions,
userscripts, build tooling, and any other non-React JS/TS. Read
`COMMON_CODING_STANDARDS.md` first. React and React Native projects also read
`REACT_STANDARDS.md`, which covers JSX/hooks-specific rules on top of these.

---

## TypeScript

- **No `any` types** — all values must be typed. `any` defeats the type checker for every
  consumer of that value downstream.
- **No `// @ts-ignore`** — fix the underlying type error instead of suppressing it.
- **Shared types centrally** — never redeclare API response types or request body shapes
  locally in a component or hook. All shared types belong in a shared types package and
  must be imported from there.

---

## Derived Values Must Be Declared After Their Dependencies

`const` declarations are not hoisted with a value — referencing a `const` before its
declaration line throws `ReferenceError: Cannot access 'X' before initialization` (the
temporal dead zone). This shows up as a cryptic minified-variable error in production
builds (e.g. `Cannot access 'm' before initialization`).

Always declare computed values after all the variables they depend on:

```js
// Wrong — loginInProgress references running before running is declared:
const loginInProgress = running && status?.message?.includes("...");
const running = !!status?.running;

// Correct — running is declared first:
const running = !!status?.running;
const loginInProgress = running && status?.message?.includes("...");
```

---

## Write Calls Must Check `res.ok`

After any `fetch` that writes data (POST/PUT/DELETE), check `res.ok` before refetching
or updating state. Silently refetching on a 4xx/5xx produces stale data with no
user-visible error.

```js
const res = await fetch("/api/...", { method: "PUT", ... });
if (!res.ok) {
  window.alert(`Save failed: ${res.status}`);
  return;
}
await refetch();
```

---

## Numeric Inputs Must Be Validated Before Sending

`parseInt` / `parseFloat` return `NaN` for empty or non-numeric input. `NaN` serialises
to `null` in JSON. Validate before sending:

```js
const days = parseInt(value, 10);
if (!Number.isFinite(days) || days < 1) {
  window.alert("Enter a valid number.");
  return;
}
```

---

## `window.confirm` — Use the Qualified Form

Always write `window.confirm(...)`, never bare `confirm(...)`. The qualified form is
unambiguous to linters and consistent with how all other global browser APIs are called.

---

## Claim a Shared Guard Before the First `await`, Not After

The same race `REACT_STANDARDS.md`'s "Guard Async Completions By Request Identity" rule
guards against in components also hits plain module-level state outside React — a
service worker or background script's in-flight-request flag, a reconnect guard, any
`let`/module variable two callbacks can both read before either one's `await` resumes.
JavaScript only yields at an `await` (or similar suspension point); every synchronous
statement before the first one in a function runs to completion before any other queued
callback gets a turn. A guard that reads a flag, `await`s something, and only then writes
the flag back true has a window — two overlapping callers (an alarm tick and a pending
timer, two message handlers) can each pass the read before either one's `await` resumes,
and both proceed:

```js
// Wrong — both overlapping callers can pass this check before either one's
// await resumes, since neither has set the flag yet:
async function connect() {
  if (connecting) return;
  const state = await chrome.storage.session.get("backoff"); // suspends here
  if (state.backoff) return;
  connecting = true;
  try { await openSocket(); } finally { connecting = false; }
}

// Correct — the flag is claimed synchronously, before the first await, so a
// second overlapping call sees it already true:
async function connect() {
  if (connecting) return;
  connecting = true;
  try {
    const state = await chrome.storage.session.get("backoff");
    if (state.backoff) return;
    await openSocket();
  } finally {
    connecting = false;
  }
}
```

As in the React rule, ownership belongs to whichever call *claimed the guard* first, not
whichever happens to finish first — put every synchronous read-and-set of the shared flag
before the function's first `await`, and release it in a `finally` so an early return or a
thrown error can't leave it stuck true.
