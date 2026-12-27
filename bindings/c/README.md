<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Genome — a vector database of the whole market" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/ci.svg)](https://github.com/wickra-lib/wickra-genome/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-genome)
[![GitHub release](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/release.svg)](https://github.com/wickra-lib/wickra-genome/releases/latest)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/license.svg)](https://github.com/wickra-lib/wickra-genome#license)

# Wickra Genome — C / C++

---

**A vector database of the whole market — for C / C++. `cargo build -p wickra-genome-c --release` — a prebuilt shared/static library plus a generated `wickra_genome.h`, no system dependencies.**

Which asset trades like this one right now, and which like no other? Give the library
candles by symbol; it keeps a vector for each and compares them.

## Install

```bash
# wickra-genome-c-<target>.tar.gz with header, shared and static library:
#   https://github.com/wickra-lib/wickra-genome/releases
```

For C++ take
[`wickra_genome.hpp`](https://github.com/wickra-lib/wickra-genome/blob/main/bindings/c/include/wickra_genome.hpp)
from the repository as well. It holds `wickra::Genome`, which frees itself and throws
`wickra::GenomeError`.

### Building from this repository (contributors)

```bash
cargo build -p wickra-genome-c --release      # into target/release/
# after a change to the ABI; CI compares the header with the committed one
cbindgen --config cbindgen.toml --crate wickra-genome-c --output include/wickra_genome.h
```

## Quick start

```c
#include "wickra_genome.h"
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    WickraGenome *g = wickra_genome_new(
        "{\"features\":[{\"kind\":\"price\",\"field\":\"close\"}],"
        "\"symbols\":[\"AAA\"]}");
    const char *cmd = "{\"cmd\":\"version\"}";
    int32_t len = wickra_genome_command(g, cmd, NULL, 0);
    char *buf = malloc((size_t)len + 1);
    wickra_genome_command(g, cmd, buf, (size_t)len + 1);
    printf("%s\n", buf);
    free(buf);
    wickra_genome_free(g);
    return 0;
}
```

### Surface

```c
typedef struct WickraGenome WickraGenome;

WickraGenome *wickra_genome_new(const char *spec_json);   /* NULL on an invalid spec */
void          wickra_genome_free(WickraGenome *handle);   /* NULL-safe */
int32_t       wickra_genome_command(WickraGenome *handle, const char *cmd_json,
                                    char *out, uintptr_t cap);
const char   *wickra_genome_version(void);                /* static NUL string */
```

A spec needs at least one feature and one symbol. An answer is fetched in two calls, and a
`feed` is still folded only once, because the handle keeps the answer until you take it:

```c
int32_t len = wickra_genome_command(g, cmd, NULL, 0);       /* without the NUL */
char *answer = malloc((size_t)len + 1);
wickra_genome_command(g, cmd, answer, (size_t)len + 1);     /* same command, same answer */
/* len < 0: -1 a null pointer, -2 cmd is not UTF-8, -3 a panic was caught */
```

An unknown symbol or an indicator that lacks its feed is told inside the JSON,
`{"ok":false,"error":...}`. The ten commands:
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-genome/blob/main/docs/ARCHITECTURE.md#the-command_json-boundary).

## Benchmark

The core finds the ten nearest of a thousand symbols in about 1.9 ms on five axes, and in
19.7 ms on fifty: [BENCHMARKS.md](https://github.com/wickra-lib/wickra-genome/blob/main/BENCHMARKS.md).

## Documentation

- **C and C++ API page:** <https://genome.wickra.org/api/c>
- **Examples:** [`genome.c` and `genome.cpp`](https://github.com/wickra-lib/wickra-genome/tree/main/examples/c)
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
