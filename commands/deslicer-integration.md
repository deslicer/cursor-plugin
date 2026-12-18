---
name: deslicer-integration
description: List, validate, or inspect tenant integrations through the deslicer CLI
---

# Deslicer integration

Follow `deslicer-getting-started` until a device session exists on the intended `--deslicer-api-url`. A tools-token `whoami` is not enough. Then follow the `deslicer-integration` skill.

1. Confirm the binary you will execute lists `integration list` in `deslicer schema`. `--version` 1.9.1 is not enough.
2. Run `deslicer -o json --no-input --deslicer-api-url URL integration list --limit 50`.
3. Do only the step the user asked for. Reads are `list`, `show`, `tools`, `templates`, `validate`, and `gdi`.
4. Do not run `integration enable`, `integration disable`, or `integration add` with `--yes` unless this message explicitly asks for that action. Dry-run is the default.
5. If add returns a portal `ui_url`, hand that to the human. Never ask for secrets.
