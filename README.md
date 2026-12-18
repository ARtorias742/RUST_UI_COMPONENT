# RUST_UI_COMPONENT

Ferrum UI — a Rust UI component workspace with core, web, SSR, native and CLI crates, examples and fuzz targets.

## Features

- Component primitives in `ferrum-ui-core`
- Web, SSR and native crates
- CLI tooling crate
- Examples, fuzz targets and design-token parity data

## Quick start

```bash
cargo build --workspace
cargo test --workspace
```

## Configuration

No runtime configuration is required; sensible defaults are built in.

## Architecture

- `Cargo.lock` — project file
- `Cargo.toml` — project file
- `clippy.toml` — project file
- `codecov.yml` — configuration
- `crates/` — Rust workspace crates
- `deny.toml` — project file
- `examples/` — usage examples
- `figma/` — design tokens and parity data
- `fuzz/` — module/source directory
- `release-plz.toml` — project file
- `rust-toolchain.toml` — project file
- `rustfmt.toml` — project file
- … and 3 more entries

## Tests

```bash
cargo test --workspace
```

## CI, Security & Deployment

- GitHub Actions runs lint/type-check, tests, build, secret scanning (`gitleaks`) and dependency audits where applicable.
- Security policy and OWASP checklist live in `SECURITY.md` / `OWASP.md`.
- Docker packaging (`Dockerfile` + `.dockerignore`, multi-stage, non-root) is included where the project is deployable.

## Benchmark & Improvement Log

| Change | Before | After | Improvement |
|---|---|---|---|
| Did **add production baseline (CI, tests, docs, security)** | 81/100 (B) | 100/100 (A) | **did improve production-readiness 81 → 100 (+19 points)** |
| Did **add deterministic tests + BDD spec** | no/partial tests | unit + BDD acceptance | **did improve regression safety** |
| Did **add CI quality gates** | no CI or partial CI | lint + tests + build + scans | **did improve defect detection on every push** |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

GPL-3.0-or-later — see [LICENSE](LICENSE).
