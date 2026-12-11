# Dependency Governance

Redshift MCP uses the dependency-governance lane from `mcp-toolkit-rs`:

- `cargo-deny` is blocking for advisories, licenses, bans, and sources.
- `cargo-audit` is blocking for RustSec advisories.
- `cargo-outdated` is advisory by default and blocking only when
  `STRICT_OUTDATED=1`.
- `scripts/rmcp_macro_runtime_pin_check.py` ensures direct `rmcp`
  dependencies use one exact SDK pin and any direct `rmcp-macros` dependency
  stays aligned with the pinned `rmcp` runtime, while allowing the recommended
  `rmcp`-with-`macros` setup.

Install the local tooling with:

```bash
cargo install --locked cargo-deny cargo-audit cargo-outdated
```

Run the full check with:

```bash
./scripts/dependency_governance_check.sh
```

The exception preflight requires Python 3.11 or later for standard-library TOML
parsing. A missing prerequisite or invalid exception record stops the script
before the audit and deny commands run.

Use the stricter stale-dependency mode only when you want dependency freshness
to block the lane:

```bash
STRICT_OUTDATED=1 ./scripts/dependency_governance_check.sh
```

When you add a new direct dependency or make a major upgrade, include a short
PR note that records why the crate is needed, which safer alternatives were
considered, and how you would roll the change back.

## Package-specific licence acceptance

The locked `ar_archive_writer` **0.5.5** uses
`Apache-2.0 WITH LLVM-exception`. It is a build dependency of `psm`, reached
through `sqlparser`'s `recursive` and `stacker` dependencies. The package's
`Cargo.toml` and bundled `LICENSE.txt` declare that expression; the source is
maintained in [rust-lang/ar_archive_writer](https://github.com/rust-lang/ar_archive_writer).

`deny.toml` accepts this expression only for that exact package version. This
retains the parser's existing stack support without adding the expression to
the repository-wide licence allowlist. A version change requires review of the
package-specific acceptance. The unused scaffold exception for
`webpki-root-certs` was removed because that package is absent from this lockfile.
Source restrictions and all advisory checks remain in force.

## Chrono maintenance migration (Ops w19008)

The previous exact-version maintenance exception for
[RUSTSEC-2026-0543](https://rustsec.org/advisories/RUSTSEC-2026-0543.html)
is removed, not renewed. The toolkit and paired RMCP runtime/macros now use
immutable qualified revisions; the published cbor-diag 0.1.13 release
uses Jiff rather than Chrono. AWS SDK test-util and capture/replay fixtures
remain unchanged. No new dependency source is permitted.

The committed Cargo-generated lockfile contains no Chrono package. Verify
the complete lock and all-feature metadata, then run the normal blocking
audit/deny and Rust validation lanes. The exception preflight and its tests
remain active. Do not restore the old exception or roll back to a Chrono
dependency graph; use a reviewed maintained replacement if remediation
requires further changes.
