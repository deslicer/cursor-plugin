---
name: deslicer-install
description: Install or update the deslicer CLI on macOS, Linux, or Windows. Use when the binary is missing, the user asks to install or update deslicer, or deslicer --version fails.
---

# Install and update the CLI

The binary is `deslicer`. The crates.io package is `deslicer-cli`. Install and update with the same channel. Do not mix Homebrew, cargo, and the release script on one machine.

Run these only when the user asked to install, update, or use Deslicer and the binary is missing or too old to run. Show the command you are about to run. Do not use `sudo` unless they ask. Do not print tokens.

## Detect

```bash
uname -s
uname -m
command -v deslicer
type -a deslicer
deslicer --version
deslicer schema --command "gdi inspect"
```

If the user asked for GDI and `schema` has no `gdi` commands, stop. Released 1.9.1 cannot run GDI. Use a GDI-capable binary the user named.

| `uname -s` | Release archive |
| --- | --- |
| Darwin, arm64 | `aarch64-apple-darwin` |
| Darwin, x86_64 | `x86_64-apple-darwin` |
| Linux, x86_64 | `x86_64-unknown-linux-musl` |
| Linux, aarch64 or arm64 | `aarch64-unknown-linux-musl` |
| Windows | No shell installer. Use the `.zip` from GitHub Releases, or `cargo install deslicer-cli` when Rust is installed. |

`deslicer update` replaces the running binary on macOS and Linux. On Windows it cannot replace a running `.exe`. Do not run it there.

## Which channel

Check in this order when a binary already exists:

1. `brew --prefix deslicer` exits 0 → Homebrew.
2. `cargo install --list` contains `deslicer-cli` → cargo.
3. Otherwise → GitHub Release binary (`deslicer update`).

When nothing is installed, pick the first channel that fits:

| Machine | Install |
| --- | --- |
| macOS with `brew` | `brew install deslicer/tap/deslicer` |
| macOS or Linux, no Homebrew | Release script below |
| Rust toolchain, user asked for cargo or source | `cargo install deslicer-cli` |
| Windows | Release `.zip`, or cargo |

## Install

Homebrew:

```bash
brew install deslicer/tap/deslicer
```

Release script. Use a user directory when `/usr/local/bin` is not writable:

```bash
curl -fsSL https://raw.githubusercontent.com/deslicer/cli/main/scripts/install.sh | bash
```

```bash
mkdir -p "$HOME/.local/bin"
DESLICER_INSTALL_DIR="$HOME/.local/bin" \
  curl -fsSL https://raw.githubusercontent.com/deslicer/cli/main/scripts/install.sh | bash
```

The script checks the SHA-256 sidecar. Re-running it updates that install. Pin a tag with `DESLICER_VERSION=v1.9.1` only when the user named a version.

cargo (Rust 1.88+):

```bash
cargo install deslicer-cli
```

If the new binary is not on `PATH`, say which directory it landed in and which `PATH` entry is missing. Do not edit the user's shell rc unless they ask.

## Update

Stay on the channel you detected.

```bash
brew upgrade deslicer
cargo install deslicer-cli --force
deslicer -o json update --check
deslicer -o json update
```

`--check` does not download the archive. `deslicer update` does, verifies the checksum, and replaces the binary. It does not install prereleases unless the user passes `--version vX.Y.Z-rc.N`.

If `deslicer update` cannot write the binary (root-owned directory), do not force it. Tell the user to re-run the release script, with `sudo` only if they want that.

A binary older than v1.6.0 cannot follow the release redirect. Update that one once with Homebrew or:

```bash
DESLICER_VERSION=v1.6.0 bash <(
  curl -fsSL https://raw.githubusercontent.com/deslicer/cli/v1.6.0/scripts/install.sh
)
```

Then run `deslicer update`.

## Verify

```bash
type -a deslicer
deslicer --version
deslicer -o json update --check
```

Report the path, the version, and `up_to_date` or `update_available`. A source build newer than the latest release reports `ahead`; leave it unless the user asked for a tagged release.

After a successful install, sign-in is `deslicer-getting-started`.
