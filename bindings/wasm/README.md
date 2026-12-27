<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Genome — a vector database of the whole market" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/ci.svg)](https://github.com/wickra-lib/wickra-genome/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-genome)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/npm.svg)](https://www.npmjs.com/package/wickra-genome-wasm)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/license.svg)](https://github.com/wickra-lib/wickra-genome#license)

# Wickra Genome — WASM

---

**A vector database of the whole market — for WASM. `npm install wickra-genome-wasm` — pure WebAssembly, runs anywhere a modern JS engine does.**

A market map that lives in the tab: the page has the candles, so it can also say which
coins belong together, and say it again when the visitor changes an axis, without asking a
server.

## Install

```bash
npm install wickra-genome-wasm     # wasm-pack's bundler build, for Vite or webpack
```

### Building from this repository (contributors)

```bash
wasm-pack build --target web      # a page without a bundler; it awaits init() first
wasm-pack build --target nodejs   # for node:test / Node.js
```

## Quick start

```js
import { Genome } from "wickra-genome-wasm";

const spec = JSON.stringify({
  features: [{ kind: "price", field: "close" }],
  symbols: ["AAA", "BBB", "CCC"],
  normalize: "z_score",
  metric: "euclid",
  seed: 24333,
});
const g = new Genome(spec);

const data = {
  AAA: [{ time: 0, open: 1, high: 1, low: 1, close: 1, volume: 0 }],
  BBB: [{ time: 0, open: 2, high: 2, low: 2, close: 2, volume: 0 }],
  CCC: [{ time: 0, open: 100, high: 100, low: 100, close: 100, volume: 0 }],
};
g.command(JSON.stringify({ cmd: "build", data }));

console.log(g.command(JSON.stringify({ cmd: "similar", symbol: "AAA", k: 2 })));
```

The engine runs single-threaded in the browser, and because every cross-section
reduction runs serially in key order, the result is byte-identical to the native
parallel run — the exact cross-language golden check.

To try another axis send `set_spec`; it empties the genome, so `build` follows. All
commands:
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-genome/blob/main/docs/ARCHITECTURE.md#the-command_json-boundary).
`new Genome` throws on a spec without features. `g.free()` releases a genome the page is
done with.

## Benchmark

The queries run on one thread everywhere, about 1.9 ms natively for ten neighbours among a
thousand symbols. Building the vectors is what a browser does more slowly, by how much
nobody has measured
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-genome/blob/main/BENCHMARKS.md)).

## Documentation

- **WebAssembly API page:** <https://genome.wickra.org/api/wasm>
- **A page with neighbours and outliers:** [`examples/wasm/genome.html`](https://github.com/wickra-lib/wickra-genome/blob/main/examples/wasm/genome.html)
- **What an axis can be:** [FEATURES.md](https://github.com/wickra-lib/wickra-genome/blob/main/docs/FEATURES.md)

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
