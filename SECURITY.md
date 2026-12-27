# Security policy

## Supported versions

Security fixes land on `main` and ship in the next release. `0.2.4` is the latest
one and the only one supported; please upgrade before you report an issue.

| Version | Supported |
|---------|-----------|
| 0.2.4 (latest) | ✅ |

## Reporting a vulnerability

Please report suspected vulnerabilities privately via
[GitHub Security Advisories](https://github.com/wickra-lib/wickra-genome/security/advisories/new),
not in public issues. We acknowledge a report within 5 working days and coordinate a
fix and disclosure timeline with you.

## Scope

In scope: a `GenomeSpec` or a feed that makes the core panic, and a similarity,
cluster or anomaly report that differs between two languages or two runs of the
same input. Genome computes over data it is handed: it runs no code from a spec
and starts no process. [THREAT_MODEL.md](THREAT_MODEL.md) says what is trusted.

## Before you install a release

Check where the file was built. The crates, wheels and sdist, the NuGet package,
the jar and the C ABI archives are attested:

```bash
gh attestation verify <file> --repo wickra-lib/wickra-genome
```

The rest is written down once for the whole family, in
[Releases and supply chain](https://docs.wickra.org/Releases-and-Supply-Chain): the
npm provenance, the signed tag, and how a dependency is chosen and audited.
