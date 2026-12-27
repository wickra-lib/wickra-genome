# Fuzzing Wickra Genome

Distances divide by standard deviations, k-means divides by cluster sizes, and both can be
zero. These [cargo-fuzz](https://rust-fuzz.github.io/book/cargo-fuzz.html) targets look for
the prices, the `k` or the command that makes the engine panic over it.

## Setup

```bash
cargo install cargo-fuzz
rustup toolchain install nightly-2026-07-01     # what the fuzz job of ci.yml uses
```

## Targets

| Target | What it exercises |
| --- | --- |
| `spec_parse` | Arbitrary bytes as a `GenomeSpec`. |
| `vector_build` | Arbitrary closing prices for three symbols, then every query over the result. |
| `kmeans` | Any `k`, zero and more than there are symbols among them, with any seed; two runs must agree. |
| `command_json` | Arbitrary bytes as a command to a working genome. |

## Run

```bash
# From the repository root:
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu spec_parse
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu vector_build
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu kmeans
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu command_json
```

Stop them when you like, or let them stop as CI does:

```bash
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu spec_parse -- -max_total_time=30
```
