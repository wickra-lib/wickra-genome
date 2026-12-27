# Wickra Genome examples — R

`genome.R` needs the [R package](../../bindings/r) and nothing else. To try it with the
engine of this checkout:

```bash
cargo build -p wickra-genome-c --release
export WKGENOME_INC="$PWD/bindings/c/include" WKGENOME_LIB="$PWD/target/release"
export LD_LIBRARY_PATH="$WKGENOME_LIB:$LD_LIBRARY_PATH"     # on Windows: PATH
R CMD INSTALL bindings/r
```

## Run

```bash
Rscript examples/r/genome.R
```

## The examples

| Example | What it does |
|---------|--------------|
| `genome.R` | Prints the neighbour and the outlier; neighbours come nearest first, anomalies largest first, so the first match is enough. |
