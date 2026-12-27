# Wickra Genome examples — Java

A small Maven project that depends on the [Java binding](../../bindings/java). In a
checkout the binding is installed into your local repository first, and the engine is built
by Cargo:

```bash
cargo build -p wickra-genome-c --release
mvn -f bindings/java/pom.xml -q install -DskipTests
```

## Run

```bash
mvn -f examples/java/pom.xml -q compile exec:exec -Dnative.lib.dir="$PWD/target/release"
```

`exec:exec` starts a JVM of its own, because native access has to be allowed on its command
line.

## The examples

| Example | What it does |
|---------|--------------|
| `src/main/java/org/wickra/genome/examples/Genome.java` | Three closes, 1, 2 and 100; the first two are neighbours, the third is the anomaly. |
