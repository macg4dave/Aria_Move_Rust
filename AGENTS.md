# AI agent instructions

Applies to Codex, Claude Code, Copilot and other coding agents. Read the relevant existing documentation before implementation. Preserve any project-specific rules.

## Engineering scope and verification

- Inspect current work, relevant code/tests and existing open issues/PRs before editing; preserve unrelated changes. Disclose unavailable checks.
- Reuse existing helpers and keep one authoritative implementation of each behaviour. Do not add speculative layers, dependencies or unrelated rewrites. Prefer one logical change per PR; around 400 changed lines is a review signal, not a hard limit. Explain larger reviewable stages first.
- Add a regression test that fails before the bug fix where feasible, and verification for new behaviour. Do not weaken assertions, hide failures, skip required tests or invent results. Review the entire diff.
- Use the highest applicable verification tier. Existing project checks remain mandatory; the tiers add evidence, not exceptions.
- Report source identity, environment, exact commands and observed exit status, actual passed/failed/ignored/skipped counts where available, missing coverage, measured regressions or not measured, and a readiness verdict. Disclose AI tool/model and role. Static checks do not prove runtime behaviour; required missing evidence means not yet verified.
- Record durable discoveries and architectural decisions in existing project docs (or a small engineering handoff when needed), with date, source identity, evidence, rationale, unresolved uncertainty and next check. Keep current behaviour distinct from plans and update user docs alongside user-visible changes.
- Never commit secrets, private runtime data or generated build output. Commit, push, publish and perform live or privileged operations only within the user's authorisation. Use isolated fixtures and temporary test environments.

Read README.md and Cargo.toml. Preserve completion-hook semantics, Rust MSRV, restricted service account, authenticated local RPC defaults, destination collision safety and source preservation. Never run tests on real downloads.

- Tier 0: documentation/link review.
- Tier 1: cargo fmt --all -- --check, cargo clippy --all-targets --all-features -- -D warnings, cargo test --all-features and cargo build --locked; check affected feature combinations.
- Tier 2: temporary-directory workflow from completion hook through verified move, including incomplete downloads, symlinks, collisions, permissions, dry-run, retries and source changes.
- Tier 3: cross-filesystem copy, concurrent modification, interruption/recovery, native Windows/Linux and package lifecycle checks in isolated environments; confirm byte-for-byte contents and no data loss before deletion.
