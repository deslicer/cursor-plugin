---
name: deslicer-install
description: Install the deslicer CLI for this machine's OS and package channel
---

# Install deslicer

Follow the `deslicer-install` skill.

1. Read `uname -s`, `uname -m`, and `command -v deslicer`.
2. If a binary is already on `PATH`, report its path and version. Do not install a second copy.
3. Otherwise install with one channel: Homebrew on macOS when `brew` exists, the release script on macOS or Linux, the GitHub Releases `.zip` or cargo on Windows.
4. Finish with `type -a deslicer` and `deslicer --version`. If the user asked for GDI, Fleet, advisories, or certificates, also run the matching `deslicer schema --command`. Released 1.9.1 has none of those paths. Then offer `/deslicer-login`.
