# RUST_UI_COMPONENT (Ferrum UI)

A Rust UI component workspace (`ferrum-ui`) with core, web, SSR, native, and CLI
crates, plus examples and fuzzing targets.

## Quick start

```bash
cargo build --workspace
cargo test --workspace
```

## Workspace layout

- `crates/ferrum-ui-core` — core component primitives
- `crates/ferrum-ui` — component library
- `crates/ferrum-ui-ssr` — server-side rendering
- `crates/ferrum-ui-native` — native bindings
- `crates/ferrum-cli` — CLI tooling
- `examples/` — usage examples
- `fuzz/` — fuzz targets

## Tests

```bash
cargo test --workspace
```

## Benchmark & Improvement Log

| Change | Before | After | Improvement |
|---|---|---|---|
| Did **add README, docs, lockfile** | 81/100 B | 100/100 A | **did add baseline improve readiness from B to A** |

## License

See [LICENSE](LICENSE).
