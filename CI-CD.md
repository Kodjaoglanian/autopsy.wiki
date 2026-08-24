# CI/CD

Autopsy uses two GitHub Actions workflows: CI for quality gates and Release for multi-platform binary builds.

---

## CI workflow

**File:** `.github/workflows/ci.yml`

Triggers on:
- Push to `main`
- Pull request to `main`

### Jobs

The CI runs three parallel jobs (fast-fail design):

#### 1. Format

```yaml
format:
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v4
    - uses: dtolnay/rust-toolchain@stable
      with:
        components: rustfmt
    - run: cargo fmt --all -- --check
```

Fails immediately if any file is not formatted. No caching needed (formatting check is fast).

#### 2. Lint (Clippy)

```yaml
lint:
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v4
    - uses: dtolnay/rust-toolchain@stable
      with:
        components: clippy
    - uses: Swatinem/rust-cache@v2
    - run: cargo clippy --all-targets -- -D warnings
```

Uses `Swatinem/rust-cache@v2` to cache compiled dependencies. Clippy runs with `-D warnings` — any warning is a failure.

#### 3. Test

```yaml
test:
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v4
    - uses: dtolnay/rust-toolchain@stable
    - uses: Swatinem/rust-cache@v2
    - run: cargo install cargo-nextest --locked || true
    - run: cargo nextest run
```

Uses `cargo-nextest` for fast, parallel test execution. Falls back to `cargo test` if nextest is not available (via the Makefile).

### Caching

`Swatinem/rust-cache@v2` is used on all jobs that require compilation. The cache is keyed by:
- Rust toolchain version
- `Cargo.lock` hash
- OS

This reduces CI time from ~5 minutes to ~1 minute on cache hits.

---

## Release workflow

**File:** `.github/workflows/release.yml`

Triggers on:
- Tag push matching `v*` (e.g., `v1.1.0`)

### Matrix build

The release builds for four targets in parallel:

| Target | OS | Archive | Asset name |
|--------|-----|---------|------------|
| `x86_64-unknown-linux-gnu` | ubuntu-latest | tar.gz | `autopsy-x86_64-unknown-linux-gnu.tar.gz` |
| `x86_64-apple-darwin` | macos-latest | tar.gz | `autopsy-x86_64-apple-darwin.tar.gz` |
| `aarch64-apple-darwin` | macos-latest | tar.gz | `autopsy-aarch64-apple-darwin.tar.gz` |
| `x86_64-pc-windows-msvc` | windows-latest | zip | `autopsy-x86_64-pc-windows-msvc.zip` |

### Build steps

Each matrix job:

1. **Checkout** the repository
2. **Install Rust toolchain** with the target triple
3. **Cache** compiled dependencies (`Swatinem/rust-cache@v2` keyed by target)
4. **Install cross-compilation deps** (Linux only: `pkg-config`, `libssl-dev`)
5. **Build** `cargo build --release --target <target>`
6. **Package:**
   - Unix: `tar -czf` the binary
   - Windows: `Compress-Archive` the `.exe`
7. **Upload** to the GitHub Release using `softprops/action-gh-release@v2`

### Asset naming convention

Assets are named `autopsy-<target-triple>.<archive>` so the `self_update` crate's built-in target matcher finds them:

```
autopsy-x86_64-unknown-linux-gnu.tar.gz
autopsy-x86_64-apple-darwin.tar.gz
autopsy-aarch64-apple-darwin.tar.gz
autopsy-x86_64-pc-windows-msvc.zip
```

The `self_update` crate looks for the full target triple (e.g., `x86_64-unknown-linux-gnu`) in the asset name. This convention ensures `autopsy update` works for all binaries, including those compiled before the `asset_identifier` fallback was added.

### Permissions

```yaml
permissions:
  contents: write
```

Required for `softprops/action-gh-release@v2` to create the release and upload assets.

### Fail behavior

```yaml
strategy:
  fail-fast: false
```

If one target fails, the others continue building. Each target is independent.

---

## Creating a release

```sh
# 1. Ensure main is clean and CI passes
git status
gh run list --limit 3

# 2. Tag the release
git tag -a v1.2.0 -m "Autopsy v1.2.0 — description"

# 3. Push the tag
git push origin v1.2.0

# 4. Watch the release workflow
gh run watch --exit-status

# 5. Verify assets
gh release view v1.2.0 --json assets --jq '.assets[].name'
```

The release workflow takes ~5-6 minutes (all targets build in parallel).

---

## Self-update flow

When a user runs `autopsy update`:

1. Query `https://api.github.com/repos/Kodjaoglanian/autopsy/releases`
2. Find the latest release with a version greater than the current binary's version
3. Find the asset matching the current target triple (e.g., `x86_64-unknown-linux-gnu`)
4. Download the asset
5. Extract the binary from the archive
6. Replace the running executable in place
7. Print the new version

The update is atomic — the binary is replaced only after successful download and extraction.

---

## See also

- [[Development]] — local build and test
- [[Installation]] — download and install release binaries
- [[Configuration]] — `autopsy update` command
