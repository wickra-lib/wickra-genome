<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Genome — a vector database of the whole market" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/ci.svg)](https://github.com/wickra-lib/wickra-genome/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-genome)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/npm.svg)](https://www.npmjs.com/package/wickra-genome)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/license.svg)](https://github.com/wickra-lib/wickra-genome#license)

# Wickra Genome — Node.js

---

**A vector database of the whole market — for Node.js. `npm install wickra-genome` — prebuilt native binary, no system dependencies.**

*People who watch this coin should also look at…* The coins that move like it, computed
from their candles and not from what other visitors clicked.

## Install

```bash
npm install wickra-genome     # Node.js 22 or newer; x64 and arm64 on Linux, macOS and Windows
```

### Building from this repository (contributors)

```bash
npm install
npm run build
npm test
```

## Quick start

```js
const { Genome } = require("wickra-genome");

const spec = {
  features: [{ kind: "price", field: "close" }],
  symbols: ["AAA", "BBB", "CCC"],
  normalize: "z_score",
  metric: "euclid",
  seed: 24333,
};
const g = new Genome(JSON.stringify(spec));

const data = {
  AAA: [{ time: 0, open: 1, high: 1, low: 1, close: 1, volume: 0 }],
  BBB: [{ time: 0, open: 2, high: 2, low: 2, close: 2, volume: 0 }],
  CCC: [{ time: 0, open: 100, high: 100, low: 100, close: 100, volume: 0 }],
};
g.command(JSON.stringify({ cmd: "build", data }));

console.log(g.command(JSON.stringify({ cmd: "similar", symbol: "AAA", k: 2 })));
console.log(g.command(JSON.stringify({ cmd: "anomaly" })));
```

Send `build` once at the start and a `feed` for each new bar; `vector`, `similar`,
`cluster` and `anomaly` read what is there. They are described in
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-genome/blob/main/docs/ARCHITECTURE.md#the-command_json-boundary).
`new Genome` throws on a bad spec; a symbol it does not know gives
`{ ok: false, error }`.

## Benchmark

`similar` over a thousand symbols blocks the event loop for about 1.9 ms with five axes and
for nearly 20 with fifty. Choose the axes with that in mind, or ask in a worker thread
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-genome/blob/main/BENCHMARKS.md)).

## Documentation

- **Node.js API page:** <https://genome.wickra.org/api/node>
- **Example:** [`examples/node/genome.js`](https://github.com/wickra-lib/wickra-genome/blob/main/examples/node/genome.js)
- **Cosine or Euclidean distance:** [METRICS.md](https://github.com/wickra-lib/wickra-genome/blob/main/docs/METRICS.md)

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
