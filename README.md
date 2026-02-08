# rustenv

A small Bash-first Rust version manager with `rbenv`-style semantics.

## Goals

- Keep the command model familiar to `rbenv` users.
- Stay simple: no plugin system, minimal moving parts.
- Use `rustup` toolchains as the backing versions.

## Commands

- `rustenv init`
- `rustenv rehash`
- `rustenv versions`
- `rustenv version`
- `rustenv local <version>`
- `rustenv global <version>`
- `rustenv shell <version>` (via shell integration)
- `rustenv which <command>`
- `rustenv exec <command> [args...]`

## Version Resolution Order

1. `RUSTENV_VERSION` environment variable
2. `.rust-version` in current directory or parent directories
3. `$RUSTENV_ROOT/version`
4. `system`

## Install / Usage

```bash
# from this repo
eval "$(./bin/rustenv init - --no-rehash bash)"
./bin/rustenv rehash

# pick a global toolchain
./bin/rustenv global stable-aarch64-apple-darwin

# per-project override
./bin/rustenv local nightly-aarch64-apple-darwin
```

## Notes

- Requires `rustup` and typical proxies in `$HOME/.cargo/bin`.
- Uses `.rust-version` (analogous to `.ruby-version`).
- Uses `~/.rustenv/shims` for shim dispatch.
