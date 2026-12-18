---
name: deslicer
description: Run the deslicer CLI for this turn, including change plans and GDI file onboarding
---

# Deslicer

Follow the `deslicer-cli` skill for this request.

1. Follow `deslicer-getting-started` until `whoami` shows a logged-in session on the intended origin. For a first sign-in, `/deslicer-login` is the same path.
2. Do only the step the user asked for. Repository setup uses `deslicer-repo-setup`. Creating or reading a plan uses `deslicer-cli-propose-inspect`. File onboarding uses `deslicer-gdi`.
3. File onboarding uses `deslicer-gdi`. Fleet hosts and apps use `deslicer-fleet`. Advisories use `deslicer-advisory`. Certificates use `deslicer-certificate`. Integrations use `deslicer-integration`.
4. Do not run `change approve`, `change reject`, `change deploy`, `change verify`, `gdi start`, `gdi resume`, `gdi discover`, `gdi rehearse`, `gdi pilot start`, `integration enable`, `integration disable`, `integration add`, or any command with `--yes` unless this message explicitly asks for that action.
