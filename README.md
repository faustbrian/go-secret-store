# go-secret-store

> **Status: planned boundary only.** This repository does not currently
> provide an installable package, runtime API, implementation contract, tag,
> or released version.

`go-secret-store` records a reserved repository identity. The frozen
cohesion review deliberately leaves its package responsibility, family,
dependencies, backends, lifecycle, ownership, error model, and sensitive-data
policy unclassified until separate repository authority defines them.

## Current boundary

The root module declaration gives repository tooling a stable identity for the
planning record. It does not establish a public package identifier or promise
that future implementation will use the inferred `secretstore` package name.

There is no production source, install command, runtime behavior, compatibility
contract, tag, or release. No consumer should import this module in its current
state.

## Planning and verification

The [repository goal](docs/goal.md) records the planning-only,
non-releasable state. The module intentionally has no cohesion classification,
because the frozen decisions withhold one for this boundary.

`scripts/check.sh` runs the same checks as CI, with tools pinned in
`tools/go.mod`. The module has no Go packages yet, so the Go steps skip it.
CI also scans secrets with gitleaks over new commits, or the full history on
the weekly schedule. Passing those checks proves only that this planning
scaffold is internally consistent. It does not prove a secret-store API or
behavior.

The [security policy](SECURITY.md) provides private reporting. The
[versioned planning threat model](docs/security/threat-model.md) covers
repository integrity and the risk of unsupported security claims; it does
not assign a future runtime responsibility or sensitive-data contract.

The planned module's minimum is Go 1.27.0; no runtime package or release is
introduced. An ordinary standalone checkout is sufficient:

```sh
scripts/check.sh
```

## License

MIT. See [LICENSE](LICENSE).

## Documentation navigation

[Complete documentation map](docs/README.md#complete-documentation-map)
