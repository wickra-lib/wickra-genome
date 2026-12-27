# Wickra Genome examples

Three symbols with one candle each, closing at 1, 2 and 100, and one axis, the closing
price. Every program builds that genome and asks two questions: who is nearest to `AAA`,
and who stands apart?

## What every example prints

```
wickra-genome 0.2.3
AAA nearest: BBB
top anomaly: CCC
```

C and C++ print the neighbours as the JSON they receive. Run the commands from the
repository root.

## Rust — `examples/rust/`

```bash
cargo run -q --manifest-path examples/rust/Cargo.toml
```

| Example | What it does |
| --- | --- |
| `src/main.rs` | Uses the crate of this checkout. |

## C / C++ — `examples/c/`

```bash
cargo build -p wickra-genome-c --release
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
ctest --test-dir examples/c/build -C Release --output-on-failure
```

| Example | What it does |
| --- | --- |
| `genome.c` | `build`, then `similar`. |
| `genome.cpp` | The same through `wickra::Genome`, with every failure in one `catch`. |

## C# — `examples/csharp/`

```bash
cargo build -p wickra-genome-c --release
dotnet run --project examples/csharp/Genome
```

| Example | What it does |
| --- | --- |
| `Genome/Program.cs` | Reads `neighbors[0]` and `anomalies[0]` with `System.Text.Json`. |

## Go — `examples/go/`

```bash
cargo build -p wickra-genome-c --release      # then stage it, see examples/go/README.md
cd examples/go && go run .
```

| Example | What it does |
| --- | --- |
| `genome.go` | Unmarshals the answers into two small structs. |

## R — `examples/r/`

```bash
R CMD INSTALL bindings/r
Rscript examples/r/genome.R
```

| Example | What it does |
| --- | --- |
| `genome.R` | Finds the first symbol of an answer with a regular expression. |

## Java — `examples/java/`

```bash
cargo build -p wickra-genome-c --release
mvn -f bindings/java/pom.xml -q install -DskipTests
mvn -f examples/java/pom.xml -q compile exec:exec -Dnative.lib.dir="$PWD/target/release"
```

| Example | What it does |
| --- | --- |
| `src/main/java/org/wickra/genome/examples/Genome.java` | A Maven project of its own that depends on the binding, as yours would. |

## Python — `examples/python/`

```bash
pip install wickra-genome
python examples/python/genome.py
```

| Example | What it does |
| --- | --- |
| `genome.py` | Dicts in, dicts out, `json` in between. |

## Node.js — `examples/node/`

`package.json` there takes `wickra-genome` from `../../bindings/node`; build that first:

```bash
( cd bindings/node && npm install --no-audit --no-fund && npx napi build --platform --release )
( cd examples/node && npm install --no-audit --no-fund )
node examples/node/genome.js
```

| Example | What it does |
| --- | --- |
| `genome.js` | Three lines printed from three answers. |

## WASM — `examples/wasm/`

```bash
wasm-pack build bindings/wasm --target web
python -m http.server 8000     # then open http://localhost:8000/examples/wasm/genome.html
```

| Example | What it does |
| --- | --- |
| `genome.html` | Puts the neighbours of `AAA` with their distances into a table. |

## Example datasets

One candle per symbol is enough for a price axis and too little for an RSI.
[`data/`](data/) has a universe with histories, for the command line tool:

| File | What it is |
|------|------------|
| [`data/universe/`](data/universe/) | four symbols, `AAA` to `DDD`, a CSV file each |
| [`data/specs/dna.json`](data/specs/dna.json) | three axes: `Rsi` of 14, `Roc` of 10 and the close |

```bash
cargo run -p wickra-genome -- --spec examples/data/specs/dna.json \
  --data examples/data/universe --op cluster --k 2
```
