<!--
  Copyright (c) 2026 ZombieTech LLC. All rights reserved.

  SPDX-License-Identifier: PolyForm-Strict-1.0.0
  See LICENSE in the project root for the full terms.

  Licensing inquiries: license@zombietech.biz
-->

# Common Runtime Standards

Part of the common standards. `COMMON_CODING_STANDARDS.md` says when to read this file.

---

## Event-Driven Design Over Polling

Default to push/event-driven mechanisms (WebSockets, SSE, webhooks, pub/sub, filesystem watchers, DB triggers/LISTEN-NOTIFY) over polling loops whenever a component needs to react to state change owned by another component. Polling is cheap to write, but it imposes a constant tax even when nothing changed, and it caps responsiveness at the poll interval — the system is always at least "one interval" late by construction.

- Before adding a `setInterval`/`setTimeout` loop, a `while True: sleep(N)` loop, or a scheduled alarm/cron tick to detect a change, ask whether the producer of that change can instead notify the consumer directly.
- If a push mechanism is added, keep the underlying data store as the single source of truth — the push channel should carry a lightweight signal ("something changed, go check") rather than being the only path data can travel, so a dropped connection or a missed message never loses state, only adds latency.
- A slow, infrequent poll (minutes, not seconds) is still the right tool as a **fallback safety net** behind a push mechanism — it bounds the worst case if the socket/webhook is down — but it should not be the primary mechanism once a push path is available.
- Don't over-apply this: a value that changes only because of direct user action within the same request/response cycle, or a one-off status check the user explicitly triggers, doesn't need an event system built around it. This rule is about recurring background checks for state owned elsewhere.

**Why:** polling that's cheap at small scale becomes the dominant source of lag and wasted work as a system grows, and the interval becomes a hard floor on responsiveness that's easy to forget until someone asks why something feels slow.

---

## Logging Format

Always configure the logging format to include **filename and line number** alongside the timestamp, level, and logger name. This is the single highest-value change for debugging — a stack trace tells you what crashed, but the log line tells you what was happening right before it.

**Python**
```python
logging.basicConfig(
    format="%(asctime)s [%(levelname)s] %(name)s (%(filename)s:%(lineno)d): %(message)s"
)
```

**Node / TypeScript** (Winston example)
```typescript
format: winston.format.printf(({ level, message, timestamp, filename, line }) =>
  `${timestamp} [${level}] (${filename}:${line}): ${message}`)
```

**Java** (Logback `logback.xml`)
```xml
<pattern>%d{HH:mm:ss} [%-5level] %logger{36} (%file:%line): %msg%n</pattern>
```

Use the bare filename (`%(filename)s` in Python, `%file` in Logback), not the full path — it keeps lines readable without losing the critical "where" context.

---

## Auto-Selected Runtime Values Must Not Silently Diverge

When startup code auto-selects a runtime value instead of using a fixed configured one
— a free port scan, an available temp directory, an auto-assigned host/interface —
check whether any *other* subsystem has that same value hardcoded or independently
configured. If one does, silent auto-selection isn't safe.

The common case is a port fallback: the configured port is busy, so the server moves to
the next free one and "starts successfully" — while a reverse proxy, an OAuth redirect
URI, a dev-server proxy target, or docs still point at the original port. The server
looks healthy; every dependent is now silently talking to the wrong address.

**Why:** the failure looks like success. Nothing errors until a request depending on the
diverged value fails, and the link between that failure and "the port auto-incremented
at startup" is non-obvious to trace.

**How to apply:**
- Before adding auto-selection for a port, host, or path, grep every place that value is
  referenced (config files, `.env`, external redirect URIs, proxy config, setup docs).
- If a dependent is fixed and can't itself be auto-derived (e.g. an OAuth redirect URI
  registered with an external provider), fail fast instead of falling back.
- If every dependent *can* derive from the same source, do that instead of duplicating
  the selection logic — read the one bound value at startup, not a second constant.

---

## A Timeout Is Not a Time Limit Until You Check the Retry Policy

When you set a short timeout on a network client so a call fails fast (a cache, a rate
limiter, a health probe, anything with a degrade-gracefully path), check the client
library's **default retry policy** too, and set it explicitly. Many clients silently retry
failed calls with backoff, so the real worst case is
`(retries + 1) × timeout + total backoff`, not `timeout`.

Known offenders: redis-py 6+ (3 retries, exponential backoff, on by default), boto3/botocore
(3–5 retries by mode), urllib3 `Retry` behind `requests` adapters, the AWS JS SDK v3,
gRPC service configs, and many HTTP SDKs generated from OpenAPI specs.

**How to apply:**
- Wherever clients are built (ideally one shared factory), pass the retry policy
  explicitly, and say in a comment why that policy was chosen.
- If the caller already handles failure (degrades, refuses, reports "unreachable"), prefer
  zero or one immediate retry. One retry still absorbs the common blip, a pooled
  connection dropped by a server restart.
- Tests that simulate an unreachable dependency should build their client with the same
  policy production uses, so they exercise production's real failure behaviour. Add one
  test that asserts the failure comes back within a bound.

**Why:** in JobHuntAssistant, every Redis client set a 1–2 s timeout to fail fast, but
redis-py's default retries made a single call against a down Redis take ~10 s (measured:
9.8 s with a 0.2 s timeout). In a real outage that stalls every request through the rate
limiter, and in tests it added ~2 minutes to the suite. Nothing errored; it was just slow.
