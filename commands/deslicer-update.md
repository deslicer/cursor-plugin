---
name: deslicer-update
description: Update the existing deslicer CLI using the channel it was installed with
---

# Update deslicer

Follow the `deslicer-install` skill's update section.

1. If `deslicer` is missing, stop and follow `/deslicer-install`.
2. Detect the channel: `brew --prefix deslicer`, then `cargo install --list`, otherwise the GitHub Release binary.
3. Homebrew: `brew upgrade deslicer`. cargo: `cargo install deslicer-cli --force`. Anything else on macOS or Linux: `deslicer -o json update --check`, then `deslicer -o json update` when `status` is `update_available`.
4. On Windows, do not run `deslicer update`. Point at the release `.zip`.
5. Finish with `type -a deslicer`, `deslicer --version`, and `deslicer -o json update --check`.
