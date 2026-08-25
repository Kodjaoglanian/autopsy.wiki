# Installation

Autopsy ships as a single static binary with no runtime dependencies. Choose whichever method fits your environment.

---

## Prerequisites

- A terminal with Unicode support (most modern terminals: iTerm2, Alacritty, Kitty, Windows Terminal, gnome-terminal)
- Minimum terminal size: 80x24 (larger is better for the detail panes)
- If ingesting from remote machines: network connectivity between the exporter host and the Autopsy host

No external services are required — no database, no message broker, no container runtime.

---

## Method 1: Install script (recommended)

### Linux / macOS

```sh
curl -fsSL https://raw.githubusercontent.com/Kodjaoglanian/autopsy/main/install.sh | sh
```

This script:
1. Detects your OS and architecture
2. Downloads the latest release asset from GitHub Releases
3. Extracts the binary to `~/.local/bin/autopsy`
4. Warns if `~/.local/bin` is not in your `$PATH`

**Custom install directory:**
```sh
curl -fsSL https://raw.githubusercontent.com/Kodjaoglanian/autopsy/main/install.sh | INSTALL_DIR=/usr/local/bin sh
```

### Windows (PowerShell)

```powershell
irm https://raw.githubusercontent.com/Kodjaoglanian/autopsy/main/install.ps1 | iex
```

This script:
1. Downloads the latest release asset
2. Extracts to `%LOCALAPPDATA%\Programs\autopsy\autopsy.exe`
3. Adds the install directory to your user `PATH`

**Custom install directory:**
```powershell
$env:INSTALL_DIR = "C:\Tools"; irm https://raw.githubusercontent.com/Kodjaoglanian/autopsy/main/install.ps1 | iex
```

---

## Method 2: Cargo

```sh
cargo install autopsy
```

Requires Rust 1.88+ ([rustup](https://rustup.rs/) recommended). The binary is installed to `~/.cargo/bin/autopsy`.

---

## Method 3: Build from source

```sh
git clone https://github.com/Kodjaoglanian/autopsy.git
cd autopsy
cargo build --release
# Binary is at target/release/autopsy
cp target/release/autopsy /usr/local/bin/
```

For development builds, see [[Development]].

---

## Method 4: Download binary directly

Download the appropriate asset from the [GitHub Releases](https://github.com/Kodjaoglanian/autopsy/releases) page:

| Platform | Asset |
|----------|-------|
| Linux x86_64 | `autopsy-x86_64-unknown-linux-gnu.tar.gz` |
| macOS x86_64 (Intel) | `autopsy-x86_64-apple-darwin.tar.gz` |
| macOS aarch64 (Apple Silicon) | `autopsy-aarch64-apple-darwin.tar.gz` |
| Windows x86_64 | `autopsy-x86_64-pc-windows-msvc.zip` |

**Linux/macOS:**
```sh
tar -xzf autopsy-x86_64-unknown-linux-gnu.tar.gz
sudo mv autopsy /usr/local/bin/
```

**Windows:**
Extract the zip and add `autopsy.exe` to your `PATH`.

---

## Verify installation

```sh
autopsy --version
```

Expected output:
```
autopsy 1.2.0
```

---

## Self-update

Once installed, update to the latest release:

```sh
autopsy update
```

This checks GitHub Releases for a newer version, downloads the correct asset for your platform, and replaces the running binary in place. See [[Configuration]] for details.

---

## Supported platforms

| Platform | Target triple | Status |
|----------|--------------|--------|
| Linux x86_64 | `x86_64-unknown-linux-gnu` | CI built, release asset |
| macOS x86_64 (Intel) | `x86_64-apple-darwin` | CI built, release asset |
| macOS aarch64 (Apple Silicon) | `aarch64-apple-darwin` | CI built, release asset |
| Windows x86_64 | `x86_64-pc-windows-msvc` | CI built, release asset |
| Linux aarch64 | `aarch64-unknown-linux-gnu` | Builds from source, no CI asset |
| Linux musl | `x86_64-unknown-linux-musl` | Builds from source, no CI asset |

---

## Next steps

- [[Quick Start]] — get telemetry flowing in 5 minutes
- [[Configuration]] — CLI flags and bind addresses
- [[Configuration]] — `autopsy tail` and `autopsy export` subcommands
- [[TUI Guide]] — learn the keybindings and workspaces
