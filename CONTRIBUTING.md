# Contributing to AIEP

Thanks for helping make creative and technical software natively usable by AI agents!

## Ways to Contribute

1. **Build an AIEP Engine**: Wrap an existing Rust (or FFI-backed) engine for `image`, `audio`, `video`, `layout`, `3d`, `ui`, or `data` using `aiep-core` and pass `aiep_core::conformance::verify_engine`.
2. **Propose Spec Extensions**: Open an issue or PR updating `SPEC.md` when a cross-domain convention (e.g., timeline addressing, streaming progress, binary attachments) benefits multiple domains.
3. **Improve the SDK**: Keep `aiep-core` minimal, fast, dependency-light, and domain-agnostic.

## Local Checks

```bash
cargo fmt --check
cargo clippy --all-targets
cargo test
```

## Licensing

All contributions are dual-licensed under MIT OR Apache-2.0.
