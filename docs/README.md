# Documentation

How a vector is made and how two of them are compared. To install a package and send it a
first command, start at [genome.wickra.org](https://genome.wickra.org) instead.

| Page | What it answers |
|------|-----------------|
| [ARCHITECTURE.md](ARCHITECTURE.md) | The engine, the `command_json` boundary and the determinism contract |
| [FEATURES.md](FEATURES.md) | The feature axes and the shape of a `GenomeSpec` |
| [FEEDS.md](FEEDS.md) | The side feeds: which indicator needs what, and why a spec is refused rather than answered with an axis that can never be ready |
| [NORMALIZATION.md](NORMALIZATION.md) | Z-score and min-max across the ready universe, per axis |
| [METRICS.md](METRICS.md) | Euclidean and cosine distance, and what each is good for |
| [CLUSTERING.md](CLUSTERING.md) | The seeded k-means, and what makes it reproducible |
| [STREAMING.md](STREAMING.md) | Feeding bar by bar against building in batch, and where the two are identical |
| [Cookbook.md](Cookbook.md) | Worked queries |

A feature names an indicator and its parameters; what the indicator computes and how many
bars it needs before it has a value is on its page at
[docs.wickra.org](https://docs.wickra.org/Indicators-Overview). The crates and bindings
are laid out in [`../ARCHITECTURE.md`](../ARCHITECTURE.md), the measured figures in
[`../BENCHMARKS.md`](../BENCHMARKS.md).

## Editing the docs

A formula in `NORMALIZATION.md`, `METRICS.md` or `CLUSTERING.md` is what the answers in
[`../golden/`](../golden/README.md) were computed with. Whoever changes one changes the
code and blesses the answers in the same pull request. The pages of genome.wickra.org are
in [wickra-genome-site](https://github.com/wickra-lib/wickra-genome-site).
