<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Genome — a vector database of the whole market" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/ci.svg)](https://github.com/wickra-lib/wickra-genome/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-genome)
[![PyPI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/pypi.svg)](https://pypi.org/project/wickra-genome/)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/license.svg)](https://github.com/wickra-lib/wickra-genome#license)

# Wickra Genome — Python

---

**A vector database of the whole market — for Python. `pip install wickra-genome` — prebuilt wheels for Linux, macOS and Windows, nothing to compile.**

What takes a feature table, a scaler, `NearestNeighbors` and `KMeans` in a notebook is one
object here: indicators to vectors, vectors to scale, neighbours, clusters and outliers,
with the same result tomorrow and on a colleague's machine.

## Install

```bash
pip install wickra-genome     # CPython 3.9 or newer, no dependencies
```

### Building from this repository (contributors)

```bash
maturin develop --release
```

## Quick start

```python
import json
from wickra_genome import Genome

spec = {
    "features": [{"kind": "price", "field": "close"}],
    "symbols": ["AAA", "BBB", "CCC"],
    "normalize": "z_score",
    "metric": "euclid",
    "seed": 24333,
}
g = Genome(json.dumps(spec))

data = {
    "AAA": [{"time": 0, "open": 1, "high": 1, "low": 1, "close": 1, "volume": 0}],
    "BBB": [{"time": 0, "open": 2, "high": 2, "low": 2, "close": 2, "volume": 0}],
    "CCC": [{"time": 0, "open": 100, "high": 100, "low": 100, "close": 100, "volume": 0}],
}
g.command(json.dumps({"cmd": "build", "data": data}))

print(g.command(json.dumps({"cmd": "similar", "symbol": "AAA", "k": 2})))
print(g.command(json.dumps({"cmd": "anomaly"})))
```

`{"cmd": "vector", "symbol": "AAA"}` returns the numbers themselves, for a model or a plot
of your own. A spec without features raises `ValueError`; an unknown symbol does not, look
for `"ok": false`. The other commands:
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-genome/blob/main/docs/ARCHITECTURE.md#the-command_json-boundary).

## Benchmark

With fifty indicators each, a hundred symbols become vectors at about 19 000 a second and a
thousand at about 34 000; every symbol is folded by itself, on all cores
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-genome/blob/main/BENCHMARKS.md)).

## Documentation

- **Python API page:** <https://genome.wickra.org/api/python>
- **Example:** [`examples/python/genome.py`](https://github.com/wickra-lib/wickra-genome/blob/main/examples/python/genome.py)
- **Z-score and min–max:** [NORMALIZATION.md](https://github.com/wickra-lib/wickra-genome/blob/main/docs/NORMALIZATION.md)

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
