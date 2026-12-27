# Wickra Genome — C / C++ examples

`genome.c` puts three symbols into a genome and prints the neighbours of the first, with
the four functions of [`wickra_genome.h`](../../bindings/c/include/wickra_genome.h).
`genome.cpp` has no buffer and no `free` in it, thanks to
[`wickra_genome.hpp`](../../bindings/c/include/wickra_genome.hpp).

## Build the library

From the workspace root:

```sh
cargo build -p wickra-genome-c --release
```

## Build and run the examples

### With CMake (portable, used by CI)

```sh
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
ctest --test-dir examples/c/build -C Release --output-on-failure
```

### Directly with a compiler

```sh
# Linux / macOS
cc examples/c/genome.c -I bindings/c/include -L target/release -lwickra_genome -lm -o genome
LD_LIBRARY_PATH=target/release ./genome        # macOS: DYLD_LIBRARY_PATH

# Windows (MinGW gcc, linking the DLL directly)
gcc examples/c/genome.c -I bindings/c/include target/release/wickra_genome.dll -lm -o genome.exe
```

## The examples

| Example | What it does |
|---------|--------------|
| `genome.c` | Prints each answer from a buffer of the length it was told. |
| `genome.cpp` | Lets the destructor free the genome and an exception report a failure. |
| `streaming_test.c` | A test: candles fed one by one give what `build` gives. |
| `golden_test.c` | A test: the answers of [`golden/`](../../golden), byte for byte. |

## Usage shape

A genome lives as long as your program: `build` it once from history, then `feed` it. If a
symbol is missing from the answers, one of its axes has no value yet, which
[`docs/FEEDS.md`](../../docs/FEEDS.md) explains.
