---
name: deslicer-certificate
description: Inspect certificate inventory or preview a deploy plan through the deslicer CLI
---

# Deslicer certificate

Follow `deslicer-getting-started` until a device session exists on the intended `--deslicer-api-url`. A tools-token `whoami` is not enough. Then follow the `deslicer-certificate` skill.

1. Confirm the binary you will execute lists `certificate list` in `deslicer schema`. `--version` 1.9.1 is not enough.
2. Run the read the user asked for with `-o json --no-input --deslicer-api-url URL`. Take `--id` from `certificate list`.
3. Do not issue certificates. Do not run `certificate deploy-plan --yes` unless this message explicitly asks to create that plan.
