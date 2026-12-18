---
name: deslicer-gdi
description: Inspect or continue GDI, UF file onboarding, or guided data ingestion through the deslicer CLI
---

# Deslicer GDI

Follow `deslicer-getting-started` until a device session exists on the intended `--deslicer-api-url`. A tools-token `whoami` is not enough for GDI. Then follow the `deslicer-gdi` skill.

1. Confirm the binary you will execute lists `gdi inspect` in `deslicer schema`. `--version` 1.9.1 is not enough. If `PATH` lacks `gdi`, stop unless the user named a GDI-capable binary, then invoke that path.
2. Run `deslicer -o json --no-input --deslicer-api-url URL gdi inspect`, using `session_deslicer_api_url` from `auth status`. Parse stdout as one JSON document. If inspect reports missing integrations, run `integration gdi`.
3. Do only the step the user asked for. Reads are `gdi inspect`, `gdi list`, `gdi status`, and `gdi pilot status`.
4. Do not run `gdi start`, `gdi resume`, `gdi discover`, `gdi rehearse`, or `gdi pilot start` unless this message explicitly asks for that action.
5. If status returns a review path or `awaiting_approval`, hand that to the signed-in owner and stop. Do not approve.
