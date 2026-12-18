---
name: deslicer-fleet
description: Inspect Fleet hosts, apps, registry, Git sources, updates, or drift through the deslicer CLI
---

# Deslicer Fleet

Follow `deslicer-getting-started` until a device session exists on the intended `--deslicer-api-url`. A tools-token `whoami` is not enough. Then follow the `deslicer-fleet` skill.

1. Confirm the binary you will execute lists `fleet hosts list` in `deslicer schema`. `--version` 1.9.1 is not enough.
2. Host reads are `fleet hosts list`, `fleet hosts show`, `fleet hosts status`, and `fleet hosts shc`. Run the read the user asked for with `-o json --no-input --deslicer-api-url URL`. Parse stdout as one JSON document. Take `--host-id` from `fleet hosts list`. Take `--installation` from `fleet apps git list`.
3. Do not run `fleet apps install --yes` unless this message explicitly asks to create that install plan.
