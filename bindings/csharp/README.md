<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Genome — a vector database of the whole market" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/ci.svg)](https://github.com/wickra-lib/wickra-genome/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-genome)
[![NuGet](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/nuget.svg)](https://www.nuget.org/packages/Wickra.Genome)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/license.svg)](https://github.com/wickra-lib/wickra-genome#license)

# Wickra Genome — C#

---

**A vector database of the whole market — for C#. `dotnet add package Wickra.Genome` — prebuilt native library, no system dependencies.**

A *more like this* button for a .NET trading screen: name a symbol and get those whose
momentum, volatility and price stand where its own stand at this bar.

## Install

```bash
dotnet add package Wickra.Genome     # .NET 8 or later
```

The package has the native engine for each platform in it, and .NET loads the one it
needs. In a checkout, `cargo build -p wickra-genome-c --release` builds it.

## Quick start

```csharp
using Wickra.Genome;

const string spec = """
{"features":[{"kind":"price","field":"close"}],
 "symbols":["AAA","BBB","CCC"],
 "normalize":"z_score","metric":"euclid","seed":24333}
""";

using var genome = new Genome(spec);
genome.Command("""{"cmd":"feed","symbol":"AAA","candle":{"time":0,"open":1,"high":1,"low":1,"close":1,"volume":0}}""");
genome.Command("""{"cmd":"feed","symbol":"BBB","candle":{"time":0,"open":2,"high":2,"low":2,"close":2,"volume":0}}""");
genome.Command("""{"cmd":"feed","symbol":"CCC","candle":{"time":0,"open":100,"high":100,"low":100,"close":100,"volume":0}}""");

Console.WriteLine(genome.Command("""{"cmd":"similar","symbol":"AAA","k":2}""")); // BBB first, then CCC
```

With `{"kind":"indicator","name":"Rsi","params":[14]}` as an axis a symbol takes part only
once its RSI has a value; until then `similar` does not know it.

An axis whose indicator reads a side feed — a reference series, a derivatives
tick, an order book, the bar's trades, the market cross-section — needs that feed
supplied, either on the `feed` (`"feeds":{…}`) or per symbol in a `build`
payload. A spec naming one without it is refused by name rather than answered
with an axis that can never become ready, which would take the whole symbol out
of similarity search, clustering and anomaly scoring.

The constructor throws `ArgumentException` on a spec it cannot read; every command and its
answer are listed in
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-genome/blob/main/docs/ARCHITECTURE.md#the-command_json-boundary).

## Benchmark

About 2.6 ms to sort a thousand symbols into eight clusters on five axes, 35 ms on fifty,
in the core ([BENCHMARKS.md](https://github.com/wickra-lib/wickra-genome/blob/main/BENCHMARKS.md)).

## Documentation

- **C# API page:** <https://genome.wickra.org/api/csharp>
- **Neighbour and outlier, read from the JSON:** [`Program.cs`](https://github.com/wickra-lib/wickra-genome/blob/main/examples/csharp/Genome/Program.cs)
- **Which indicator needs which feed:** [FEEDS.md](https://github.com/wickra-lib/wickra-genome/blob/main/docs/FEEDS.md)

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
