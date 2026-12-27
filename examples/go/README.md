# Wickra Genome examples — Go

`genome.go` shows how an answer of the [Go binding](../../bindings/go) becomes a struct:
name the fields you want and let `encoding/json` skip the rest. The library for a checkout
is staged by hand:

```bash
cargo build -p wickra-genome-c --release
mkdir -p bindings/go/lib/linux_amd64      # the directory of your GOOS_GOARCH
cp target/release/libwickra_genome.so bindings/go/lib/linux_amd64/
```

## Run

```bash
cd examples/go && go run .
```

## The examples

| Example | What it does |
|---------|--------------|
| `genome.go` | Prints `BBB` as the neighbour of `AAA` and `CCC` as the outlier. |
