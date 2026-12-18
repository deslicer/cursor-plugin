---
name: deslicer-advisory
description: Inspect security advisory exposure or preview a remediation through the deslicer CLI
---

# Deslicer advisory

Follow `deslicer-getting-started` until a device session exists on the intended `--deslicer-api-url`. A tools-token `whoami` is not enough. Then follow the `deslicer-advisory` skill.

1. Confirm the binary you will execute lists `advisory summary` in `deslicer schema`. `--version` 1.9.1 is not enough.
2. Run the read the user asked for with `-o json --no-input --deslicer-api-url URL`. `advisory remediate-preview` needs `--svd` and `--host` or `--group`.
3. Do not pass `--yes` on `advisory status`, `advisory remediate`, or `advisory mitigate` unless this message explicitly asks for that action.
