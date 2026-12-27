<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Genome — a vector database of the whole market" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/ci.svg)](https://github.com/wickra-lib/wickra-genome/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-genome)
[![r-universe](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/r-universe.svg)](https://wickra-lib.r-universe.dev)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/license.svg)](https://github.com/wickra-lib/wickra-genome#license)

# Wickra Genome — R

---

**A vector database of the whole market — for R. `install.packages("wickragenome", repos = "https://wickra-lib.r-universe.dev")` — over the C ABI via `.Call`, prebuilt library fetched on install.**

A cross-section of the market as observations and indicators as variables, already
standardised: ask for the nearest neighbours of an asset, a k-means partition or the
outliers, as you would of any data matrix.

## Install

```r
install.packages("wickragenome", repos = "https://wickra-lib.r-universe.dev")
```

R 4.1 or later and a C compiler, on Windows Rtools; the engine of this version is
downloaded while it installs.

### Building from this repository (contributors)

With the two variables set, your own build is used:

```bash
cargo build -p wickra-genome-c --release
export WKGENOME_INC="$PWD/bindings/c/include" WKGENOME_LIB="$PWD/target/release"
R CMD INSTALL bindings/r
Rscript bindings/r/tests/run_tests.R     # target/release on LD_LIBRARY_PATH, DYLD_LIBRARY_PATH or PATH
```

## Quick start

```r
library(wickragenome)

spec <- paste0(
  '{"features":[{"kind":"price","field":"close"}],',
  '"symbols":["AAA","BBB","CCC"],"normalize":"z_score","metric":"euclid","seed":24333}'
)
g <- wkgenome_new(spec)

data <- paste0(
  '{"AAA":[{"time":0,"open":1,"high":1,"low":1,"close":1,"volume":0}],',
  '"BBB":[{"time":0,"open":2,"high":2,"low":2,"close":2,"volume":0}],',
  '"CCC":[{"time":0,"open":100,"high":100,"low":100,"close":100,"volume":0}]}'
)
wkgenome_command(g, paste0('{"cmd":"build","data":', data, "}"))

cat(wkgenome_command(g, '{"cmd":"similar","symbol":"AAA","k":2}'), "\n")
cat(wkgenome_command(g, '{"cmd":"anomaly"}'), "\n")
```

Unlike `kmeans()`, `cluster` does not look at `set.seed()`; the `seed` in the spec decides,
and it decides the same way on every platform. A wrong command returns `"ok":false` with a
reason and does not stop the script. The rest of them:
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-genome/blob/main/docs/ARCHITECTURE.md#the-command_json-boundary).

## Benchmark

For a thousand assets on fifty indicators: about 19.7 ms for ten neighbours, 35 ms for
eight clusters, measured on the core
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-genome/blob/main/BENCHMARKS.md)).

## Documentation

- **R API page:** <https://genome.wickra.org/api/r>
- **Example:** [`examples/r/genome.R`](https://github.com/wickra-lib/wickra-genome/blob/main/examples/r/genome.R)
- **Questions and the commands for them:** [Cookbook.md](https://github.com/wickra-lib/wickra-genome/blob/main/docs/Cookbook.md)

## Security

Found a security issue? **Please don't open a public issue.** Report it privately
via the repository's *Security* tab (*"Report a vulnerability"*) or email
**support@wickra.org** with a subject line starting `[wickra security]`. Full
policy: <https://github.com/wickra-lib/wickra-genome/blob/main/SECURITY.md>.

## Disclaimer

Wickra Genome is research and analytics software. Its similarity, clustering and
anomaly outputs are not investment advice, and nothing here is a recommendation
to trade. Use at your own risk.

## License

Licensed under either of [Apache-2.0](https://github.com/wickra-lib/wickra-genome/blob/main/LICENSE-APACHE)
or [MIT](https://github.com/wickra-lib/wickra-genome/blob/main/LICENSE-MIT) at your option.
