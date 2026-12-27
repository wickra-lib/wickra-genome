<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Genome — a vector database of the whole market" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/ci.svg)](https://github.com/wickra-lib/wickra-genome/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-genome)
[![Maven Central](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/maven.svg)](https://central.sonatype.com/artifact/org.wickra/wickra-genome)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-genome/license.svg)](https://github.com/wickra-lib/wickra-genome#license)

# Wickra Genome — Java

---

**A vector database of the whole market — for Java. `org.wickra:wickra-genome` — prebuilt native library inside the jar, no JNI, no system dependencies.**

Diversify by behaviour instead of by sector: cluster your universe on the indicators you
trade by, and see which holdings are the same bet.

## Requirements

**JDK 22 or later**, started with `--enable-native-access=ALL-UNNAMED`; without the flag it
warns that the engine is native code.

## Install

Maven:

```xml
<dependency>
  <groupId>org.wickra</groupId>
  <artifactId>wickra-genome</artifactId>
  <version>0.2.3</version>
</dependency>
```

Gradle:

```kotlin
implementation("org.wickra:wickra-genome:0.2.3")
```

The engine for your platform is unpacked from the jar at the first use. To run another
build of it, name its folder with `-Dnative.lib.dir=<dir>`.

### Building from this repository (contributors)

```bash
cargo build -p wickra-genome-c             # the tests look in target/debug
mvn -f bindings/java/pom.xml test
```

## Quick start

```java
import org.wickra.genome.Genome;

String spec = "{\"features\":[{\"kind\":\"price\",\"field\":\"close\"}],"
        + "\"symbols\":[\"AAA\",\"BBB\",\"CCC\"],\"normalize\":\"z_score\","
        + "\"metric\":\"euclid\",\"seed\":24333}";
try (Genome g = new Genome(spec)) {
    String data = "{\"AAA\":[{\"time\":0,\"open\":1,\"high\":1,\"low\":1,\"close\":1,\"volume\":0}],"
            + "\"BBB\":[{\"time\":0,\"open\":2,\"high\":2,\"low\":2,\"close\":2,\"volume\":0}],"
            + "\"CCC\":[{\"time\":0,\"open\":100,\"high\":100,\"low\":100,\"close\":100,\"volume\":0}]}";
    g.command("{\"cmd\":\"build\",\"data\":" + data + "}");
    System.out.println(g.command("{\"cmd\":\"similar\",\"symbol\":\"AAA\",\"k\":2}"));
}
```

For the clusters send `{"cmd":"cluster","k":2}` instead. The same `seed` gives the same
clusters, on every run and every machine. A spec that is wrong throws
`IllegalArgumentException`, a command that is wrong comes back with `"ok":false`; all of
them are in
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-genome/blob/main/docs/ARCHITECTURE.md#the-command_json-boundary).

## Benchmark

Eight clusters over a thousand symbols take the core about 2.6 ms with five axes. The time
grows with the axes and with the rounds k-means needs to settle
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-genome/blob/main/BENCHMARKS.md)).

## Documentation

- **Java API page:** <https://genome.wickra.org/api/java>
- **Example:** [`Genome.java`](https://github.com/wickra-lib/wickra-genome/blob/main/examples/java/src/main/java/org/wickra/genome/examples/Genome.java)
- **How the clusters are seeded:** [CLUSTERING.md](https://github.com/wickra-lib/wickra-genome/blob/main/docs/CLUSTERING.md)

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
