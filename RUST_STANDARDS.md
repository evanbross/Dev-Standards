<!--
  Copyright (c) 2026 ZombieTech LLC. All rights reserved.

  SPDX-License-Identifier: PolyForm-Strict-1.0.0
  See LICENSE in the project root for the full terms.

  Licensing inquiries: license@zombietech.biz
-->

# Rust Coding Standards

Read [Common Coding Standards](COMMON_CODING_STANDARDS.md) and
[Testing Standards](TESTING_STANDARDS.md) first. For code that uses a database,
also follow [Database Standards](DATABASE_STANDARDS.md).

## Style and API Design

- **Always run `cargo fmt --all` after editing Rust code, before committing**, and
  check it in the pre-push gate with `cargo fmt --all -- --check`. Put any style
  choices in `rustfmt.toml` so every run agrees. If a codebase was never
  formatted, format all of it once in a commit of its own and list that commit in
  `.git-blame-ignore-revs`.
- Use Clippy to catch common mistakes. Fix the cause of a lint where practical.
  Keep exceptions local and explain why they are needed.
- Use `snake_case` for modules, functions, and variables, `UpperCamelCase` for
  types, traits, and enum variants, and `SCREAMING_SNAKE_CASE` for constants and
  statics. Use standard conversion names and traits such as `as_ref`,
  `From`, and `TryFrom`.
- Keep modules and fields private by default. Expose only the visibility a caller
  needs. Keep executable entry points focused on configuration, wiring, and
  shutdown.
- Use enums for finite states and newtypes for values that must stay distinct,
  such as `TenantId` and `RecipeId`. Validate invariants at construction and use
  private fields when callers could otherwise bypass them.
- Use straightforward control flow. Introduce traits and generics where callers
  need interchangeable behavior or the abstraction removes real duplication.
- Document public contracts with rustdoc. Describe meaningful errors, panic
  conditions, and safety obligations under `# Errors`, `# Panics`, and
  `# Safety` as applicable. Add runnable examples when usage needs illustration.

[Rust API Guidelines](https://rust-lang.github.io/api-guidelines/)

## Ownership and Resource Management

- Borrow inputs when the callee only needs to read them. Prefer `&str` and
  `&[T]` for read-only text and sequences. Take ownership when the callee stores
  or consumes the value.
- Use `Clone`, `Arc`, and interior mutability when the ownership model calls
  for them. When you reach for one of them to resolve a compiler error, first check
  whether borrowing or moving the value expresses the intended lifetime.
- Use RAII for resource cleanup. Make finalization explicit when the caller must
  observe a failure, such as committing a transaction or flushing a writer.
- Use `Path` and `PathBuf` for filesystem paths. Use checked conversions and
  arithmetic when input can exceed the destination range.

## Errors and Input Validation

- Use `Option` for normal absence and `Result` for operations that can fail.
  Propagate errors with `?` and add context where it helps identify the failed
  operation. Preserve original error causes.
- Expose typed error variants when callers need to distinguish outcomes. At an
  executable boundary, an error report with context may be sufficient. At a
  service boundary, translate internal failures into stable client-facing errors.
- Handle invalid input, missing data, configuration failures, and I/O errors
  through ordinary error paths. Reserve panics for programming errors and tests.
  Use `expect` only when the invariant is clear and the message explains it.
- Parse and validate inputs at their boundary. Keep credentials and sensitive
  user data out of error responses, logs, and debug output.

## Async and Concurrency

- Keep blocking I/O and sustained CPU work off async executor threads. Use async
  APIs or a bounded worker pool appropriate to the workload.
- Keep locks narrowly scoped. Release synchronous lock guards before awaiting.
  Use bounded queues and concurrency limits for work that can grow with input.
- Give background tasks an owner. Observe their failures and define how they
  stop during shutdown. For external calls, set timeouts and account for what
  may have happened remotely when a call times out or gets cancelled.
- Retry operations only when their semantics allow it. Use idempotency or
  reconciliation for writes whose outcome may be uncertain.

## Unsafe Rust and FFI

- Prefer safe Rust. Keep necessary `unsafe` operations in small, explicit blocks
  behind an interface whose invariants can be reviewed.
- Put a `// SAFETY:` comment at each unsafe operation or block explaining why
  its preconditions hold. Document caller obligations on public unsafe APIs.
- At FFI boundaries, establish who owns allocations, how long pointers remain
  valid, and how calls and unwinding cross the boundary. Test supported targets
  and use tools such as Miri where applicable.

[Rust Reference on unsafety](https://doc.rust-lang.org/reference/unsafety.html)

## Cargo and Dependencies

- Declare the edition in `Cargo.toml`. If the project promises a minimum
  supported Rust version, declare it with `rust-version` and test it.
- Commit `Cargo.lock` for applications. Use `--locked` in verification and
  release builds that use a checked-in lockfile.
- Check a dependency's maintenance, license, advisories, and transitive
  footprint before adding it. Enable only the features the project needs and
  keep project-defined features additive. Use `cargo tree -e features` to
  inspect which features dependency resolution enables.
- Test the feature combinations and targets the project supports.

[Cargo Book on dependency locking](https://doc.rust-lang.org/cargo/guide/cargo-toml-vs-cargo-lock.html)
and [minimum Rust versions](https://doc.rust-lang.org/cargo/reference/rust-version.html)

## Testing and Verification

- Use unit tests for logic and module invariants, integration tests for public
  behavior and real boundaries, and doc tests for public usage examples.
- Exercise database queries against the real schema. Test malformed input and
  failure paths. For scoped data, test access across scopes as well as within
  them. For concurrent work, use synchronization to control ordering in tests.
- When replacing an implementation, verify the behavior existing callers rely
  on, including serialization, status codes, and stored data.
- Run the following checks from the Cargo workspace root for projects with a
  committed lockfile. Add explicit feature and target checks as applicable.

```text
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo test --workspace --locked
```
