# Wickra Genome examples — C#

`Genome/Program.cs` asks the [C# binding](../../bindings/csharp) for the nearest neighbour
and the outlier among three symbols. The engine it loads is the one of your checkout:

```bash
cargo build -p wickra-genome-c --release
```

## Run

```bash
dotnet run --project examples/csharp/Genome
```

## The examples

| Example | What it does |
|---------|--------------|
| `Genome/Program.cs` | One `build`, two questions, three lines of output. |
