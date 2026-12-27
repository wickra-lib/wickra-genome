<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Genome — a vector database of the whole market" width="100%"></a>
</p>

[![Built on Wickra](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/built-on.svg)](https://github.com/wickra-lib/wickra)
[![Status](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/status.svg)](https://github.com/wickra-lib/wickra-genome)
[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/ci.svg)](https://github.com/wickra-lib/wickra-genome/actions/workflows/ci.yml)
[![CodeQL](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/codeql.svg)](https://github.com/wickra-lib/wickra-genome/actions/workflows/codeql.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-genome)
[![GitHub release](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/release.svg)](https://github.com/wickra-lib/wickra-genome/releases/latest)
[![crates.io](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/crates.svg)](https://crates.io/crates/wickra-genome)
[![PyPI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/pypi.svg)](https://pypi.org/project/wickra-genome/)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/npm.svg)](https://www.npmjs.com/package/wickra-genome)
[![NuGet](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/nuget.svg)](https://www.nuget.org/packages/Wickra.Genome)
[![Maven Central](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/maven.svg)](https://central.sonatype.com/artifact/org.wickra/wickra-genome)
[![Go module](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/go.svg)](https://pkg.go.dev/github.com/wickra-lib/wickra-genome-go)
[![R-universe](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/r-universe.svg)](https://wickra-lib.r-universe.dev)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/license.svg)](#license)
[![OpenSSF Scorecard](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/scorecard.svg)](https://scorecard.dev/viewer/?uri=github.com/wickra-lib/wickra-genome)
[![OpenSSF Best Practices](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/best-practices.svg)](https://www.bestpractices.dev/projects/18837)
[![Build provenance](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/provenance.svg)](https://github.com/wickra-lib/wickra-genome/attestations)
[![Docs](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/docs.svg)](https://genome.wickra.org)
[![Verified across 10 languages](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/verified.svg)](golden/)

---

**A vector database of the whole market: every asset as a live feature vector
over the streaming indicators. Similarity search, clustering and anomaly
detection over microstructure DNA.**

Every asset has a shape — the momentum, volatility, flow and microstructure
signature of how it is trading *right now*. Wickra Genome turns that shape into a
feature vector, one coordinate per `wickra-core` streaming indicator, and lets you
query the whole market by it: **find every asset behaving like X right now**,
cluster the market into regimes, or flag the assets whose DNA has gone anomalous.

Genome is one data-driven core, `wickra-genome-core`: it builds each asset's vector from
the same `wickra-core` indicators the rest of the ecosystem uses, then runs
similarity search, seeded k-means clustering and anomaly scoring over the
cross-section. The core is exposed as a **JSON-over-C-ABI data API**
(`command_json`) in **Rust, Python, Node.js, WASM, C, C++, C#, Go, Java and R**,
plus a reference CLI.

To start in your language see **[genome.wickra.org](https://genome.wickra.org)**. Which
indicators can be an axis, and what each measures, is in the
[indicator catalogue](https://docs.wickra.org/Indicators-Overview).

- **Batch** — `build(data, spec)` folds every symbol's whole history into a vector.
- **Streaming** — `feed(symbol, candle)`, O(1) per tick, over the state so far.
- **Side feeds** — an axis whose indicator reads a reference series, a derivatives tick, an order book, the bar's trades or the market cross-section gets it, or the spec is refused by name.

```rust
use wickra_genome_core::{build, GenomeSpec, SymbolInput};
use std::collections::BTreeMap;

let spec = GenomeSpec::from_json(r#"{
    "symbols":  ["AAA", "BBB"],
    "features": [{"kind": "indicator", "name": "Rsi", "params": [14]},
                 {"kind": "price", "field": "close"}],
    "normalize": "z_score", "metric": "euclid"
}"#)?;

let mut data: BTreeMap<String, SymbolInput> = BTreeMap::new();
data.insert("AAA".into(), candles.into());

let genome = build(&data, &spec)?;
println!("{:?}", genome.similar("AAA", 5)?);
```

## Status

**0.2.3 — the current release.** All four queries work in all ten languages, in batch and
bar by bar. The command line tool alone comes with
`cargo install wickra-genome`. [ROADMAP.md](ROADMAP.md) has what is done, what is
open and what is not planned.

## Documentation

- [ARCHITECTURE](docs/ARCHITECTURE.md) — the engine, the `command_json` boundary and the determinism contract.
- [FEATURES](docs/FEATURES.md) — the feature axes and the `GenomeSpec` JSON.
- [FEEDS](docs/FEEDS.md) — the side feeds an indicator reads beyond the candle, and why a spec is refused rather than answered with an axis that can never be ready.
- [NORMALIZATION](docs/NORMALIZATION.md) — the cross-section z-score and min–max formulas.
- [METRICS](docs/METRICS.md) — the cosine and euclidean distance metrics.
- [CLUSTERING](docs/CLUSTERING.md) — seeded k-means++ and the portable PRNG.
- [STREAMING](docs/STREAMING.md) — streaming (`feed`) equals batch (`build`).
- [Cookbook](docs/Cookbook.md) — worked recipes.

## How it works

1. A [`GenomeSpec`](docs/FEATURES.md) fixes the feature axes (indicator outputs
   and price fields), the cross-section normalization and the distance metric.
2. Each symbol's candles fold, in O(1) per bar, into a raw vector — one value per
   feature — through the `wickra-core` streaming indicators.
3. The cross-section of raw vectors is [normalized](docs/NORMALIZATION.md), then
   four queries run over it: `vector` (one symbol's axes), `similar` (k nearest
   neighbours), `cluster` ([seeded k-means](docs/CLUSTERING.md)) and `anomaly`
   (nearest-neighbour outlier scores).

Determinism is enforced end to end — `BTreeMap` symbol ordering, serial
key-order reductions, a portable `SplitMix64` PRNG for k-means and fixed `1e-8`
output rounding — so the batch and [streaming](docs/STREAMING.md) paths and every
language binding return byte-identical answers.

## Quickstart

The CLI over a spec and a directory of per-symbol CSVs:

```bash
cargo run -p wickra-genome -- \
  --spec examples/data/specs/dna.json \
  --data examples/data/universe \
  --op similar --symbol AAA --k 3
```

```text
nearest neighbors of AAA
  BBB           1.97356645
  DDD           2.31586356
  CCC           2.37662303
```

From Rust:

```rust
use wickra_genome_core::Genome;

let mut g = Genome::new(
    r#"{"features":[{"kind":"price","field":"close"}],
        "symbols":["AAA","BBB","CCC"],"metric":"euclid"}"#,
)?;
g.command_json(r#"{"cmd":"build","data":{
    "AAA":[{"time":0,"open":1,"high":1,"low":1,"close":1,"volume":0}],
    "BBB":[{"time":0,"open":2,"high":2,"low":2,"close":2,"volume":0}],
    "CCC":[{"time":0,"open":100,"high":100,"low":100,"close":100,"volume":0}]}}"#);
println!("{}", g.command_json(r#"{"cmd":"similar","symbol":"AAA","k":2}"#));
// {"neighbors":[{"symbol":"BBB",...},{"symbol":"CCC",...}]}
```

## GenomeSpec and the queries

A spec is a serde value, not code — the same JSON drives every language:

```json
{
  "features": [
    { "kind": "indicator", "name": "Rsi", "params": [14] },
    { "kind": "indicator", "name": "Roc", "params": [10] },
    { "kind": "price", "field": "close" }
  ],
  "symbols": ["AAA", "BBB", "CCC", "DDD"],
  "normalize": "z_score",
  "metric": "euclid",
  "seed": 24333
}
```

- **[Features](docs/FEATURES.md)** — each axis is a streaming-indicator output
  (`indicator`) or a raw OHLCV field (`price`), in the order they appear.
- **[Normalization](docs/NORMALIZATION.md)** — `z_score` or `min_max`, applied
  across the cross-section before any distance is taken.
- **[Metric](docs/METRICS.md)** — `cosine` or `euclid`.
- **Queries** — `vector`, `similar` (k nearest), `cluster`
  ([seeded k-means](docs/CLUSTERING.md), `k` clusters) and `anomaly`.

## Use in any language

A question to the genome is a line of JSON, so it looks the same everywhere. In Python,
with `data` as in the Rust example above:

```python
from wickra_genome import Genome
import json

g = Genome(json.dumps({
    "features": [{"kind": "price", "field": "close"}],
    "symbols": ["AAA", "BBB", "CCC"], "metric": "euclid",
}))
g.command(json.dumps({"cmd": "build", "data": data}))
print(g.command(json.dumps({"cmd": "similar", "symbol": "AAA", "k": 2})))
```

How to install it and what comes next: [Python](bindings/python/README.md),
[Node.js](bindings/node/README.md), [WebAssembly](bindings/wasm/README.md),
[C and C++](bindings/c/README.md), [C#](bindings/csharp/README.md),
[Go](bindings/go/README.md), [Java](bindings/java/README.md), [R](bindings/r/README.md);
the crate is `wickra-genome-core`. The programs in [`examples/`](examples/) look for the
nearest neighbour and the outlier among three symbols.

## Project layout

| Path                    | What                                                        |
|-------------------------|-------------------------------------------------------------|
| `crates/genome-core`    | The vector engine and the `command_json` boundary.          |
| `crates/genome-cli`     | The reference CLI (`wickra-genome`).                        |
| `crates/genome-bench`   | Criterion benchmarks.                                        |
| `bindings/`             | The ten language bindings (`python`, `node`, `wasm`, `c` + go/csharp/java/r). |
| `golden/`               | The generate-once / replay-everywhere byte-golden corpus.   |
| `examples/`             | A runnable example per language.                            |

## Building everything from source

```bash
cargo build --workspace --all-features                 # Rust core + CLI + C ABI
(cd bindings/python && maturin develop --release)      # Python
(cd bindings/node   && npm ci && npm run build)        # Node
(cd bindings/wasm   && wasm-pack build --target web)   # WASM
(cd bindings/csharp && dotnet build)                   # C#
(cd bindings/go     && go build ./...)                 # Go
(cd bindings/java   && mvn -q package)                 # Java
R CMD INSTALL bindings/r                               # R
```

The last four call the C library, so `cargo build -p wickra-genome-c` comes before them,
and its result belongs on the loader path.

## Testing

```bash
cargo test --workspace --all-features
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo fmt --all --check
```

In every binding the five specs of [`golden/`](golden/) are run through all four queries
over six symbols, and each answer must equal the stored one to the byte.
`python scripts/check_binding_surface.py` asserts the ten surfaces stayed in step.

## Requirements

Rust 1.87 builds the workspace, 1.88 the Node.js binding too. A binding runs on Python 3.9,
Node.js 22, Go 1.23, Java 22, .NET 8 or R 4.1 and later.

Genome depends on `wickra-core` and `wickra-data` for the indicators and the
candle reader, resolves indicators through `wickra-backtest-core`, and — behind
the `live` feature — uses `wickra-exchange` for a live market feed. All four come
from crates.io.

## Benchmarks

A thousand symbols on five axes: about 169 000 vectors a second to build them, 1.9 ms to
find ten neighbours of one, 2.6 ms for eight clusters. Fifty axes make it 34 000, 19.7 ms
and 35 ms ([BENCHMARKS.md](BENCHMARKS.md)). Reproduce with `cargo bench -p genome-bench`
(and `--no-default-features` for the single-threaded path).

## Ecosystem

Every axis that is an indicator is one of
[**wickra**](https://github.com/wickra-lib/wickra), found by its name in the registry of
[**wickra-backtest**](https://github.com/wickra-lib/wickra-backtest). Two projects ask a
question close to this one:

- [**wickra-shazam**](https://github.com/wickra-lib/wickra-shazam) — compares an asset
  with its own past, where Genome compares it with the others today.
- [**wickra-screener**](https://github.com/wickra-lib/wickra-screener) — finds the symbols
  that meet a condition you can write down, where Genome finds those that look like one
  you name.

What else there is: [github.com/wickra-lib](https://github.com/wickra-lib).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Security

See [SECURITY.md](SECURITY.md) and [THREAT_MODEL.md](THREAT_MODEL.md). Genome reads
recorded market data and specs only — no keys, no order placement.

## License

Licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or
  <http://www.apache.org/licenses/LICENSE-2.0>)
- MIT license ([LICENSE-MIT](LICENSE-MIT) or <http://opensource.org/licenses/MIT>)

at your option. Use it, fork it, modify it, redistribute it — commercially or
not — file issues, send pull requests; all welcome.

### Contribution

Unless you explicitly state otherwise, any contribution intentionally submitted
for inclusion in the work by you, as defined in the Apache-2.0 license, shall be
dual licensed as above, without any additional terms or conditions.

## Disclaimer

Wickra Genome is research and analytics software. Its similarity, clustering and
anomaly outputs are not investment advice, and nothing here is a recommendation
to trade. Use at your own risk.

---

<p align="center">
  <a href="https://github.com/wickra-lib/wickra-genome">
    <img alt="GitHub stars" src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/stars.svg">
  </a>
  <a href="https://github.com/wickra-lib/wickra-genome/network/members">
    <img alt="GitHub forks" src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/forks.svg">
  </a>
  <a href="https://github.com/wickra-lib/wickra-genome/issues">
    <img alt="GitHub issues" src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/issues.svg">
  </a>
</p>

<p align="center">
  Built on <a href="https://github.com/wickra-lib/wickra">Wickra</a>. If it saved you time, the cheapest way to say thanks is to ⭐ the repo.
</p>

<p align="center">
  <img alt="wickra-genome star history" width="640"
       src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/star-history.svg">
</p>
