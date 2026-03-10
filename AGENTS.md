# AGENTS.md — deterministic-rng

> Local implementation rules for the `deterministic-rng` crate.
> Canonical design authority lives in the Iron Curtain design-doc repository.

## Canonical Design Authority (Do Not Override Locally)

- Design docs repo: `https://github.com/iron-curtain-engine/iron-curtain-design-docs`
- Design-doc baseline revision: `HEAD`

Primary canonical references:

- `src/decisions/09a/D076-standalone-crates.md` — standalone crate extraction strategy
- `src/18-PROJECT-TRACKER.md` — execution overlay, milestone ordering

## Non-Negotiable Rule: No Silent Design Divergence

If implementation reveals a missing detail, contradiction, or infeasible design path:

- do **not** silently invent a new canonical behavior
- open a design-gap/design-change request in the design-doc repo
- mark local work as `implementation placeholder` or `blocked on Pxxx`

## Critical Rules for This Crate

### 1. Algorithm Output is Frozen

Once a seed produces specific output, that mapping is **permanent**. Existing
replays and saves depend on exact reproducibility. The algorithm (xoshiro256**)
must never be changed in a way that alters output for any seed.

### 2. No Floating-Point Operations

All random number generation is integer-only. Floating-point would introduce
platform-dependent rounding.

### 3. Platform-Identical Results

Every operation must produce bit-identical results on x86, ARM, and WASM.
The CI matrix verifies this across platforms.

### 4. No IC Dependencies

This crate must **never** depend on any `ic-*` crate. It is a standalone library
usable by any project regardless of license.

### 5. `#![no_std]` by Default

The crate uses `#![no_std]` with optional `std` and `alloc` features.

### 6. No GPL Dependencies

`cargo deny check licenses` must pass. The `deny.toml` rejects GPL dependencies.

## Local Rules

- **Language:** Rust (2021 edition)
- **Build:** `cargo build`
- **Test:** `cargo test`
- **Lint:** `cargo clippy -- -D warnings`
- **Format:** `cargo fmt --check`
- **License check:** `cargo deny check licenses`

## Current Implementation Target

- Active milestone: `M1`/`M2`
- Active `G*` steps: `G6` (sim tick loop), `G8` (combat — damage spread)
- Current blockers: none known

## Execution Overlay Mapping

- **Milestone:** `M1`/`M2`
- **Priority:** `P-Core`
- **Feature Cluster:** D076 Tier 1
- **Depends on:** none (standalone from inception)
