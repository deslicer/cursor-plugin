---
name: deslicer-login
description: Install the deslicer CLI if needed and sign the user in with device login
---

# Sign in to Deslicer

Follow the `deslicer-getting-started` skill.

1. Follow `deslicer-install` until `deslicer --version` exits 0. Do not assume Homebrew.
2. Run `deslicer -o json --no-input auth status` and `deslicer -o json --no-input auth whoami`.
3. If `logged_in` is true, report the identity, the session portal, and whether `api_url_drift` is true. Drift means the default URL differs. Commands still use the saved session. Do not start another login.
4. Otherwise run `deslicer -o json --no-input --deslicer-api-url PORTAL auth login --no-wait`. The portal is the one the user named, otherwise `https://api.deslicer.ai`. Show `verification_uri_complete` and `user_code`. Stop until the user says they approved. Then run `auth login --wait` with the same portal. On a GDI-capable binary that resumes the stored code. Released 1.9.1 starts a new code, so keep one `--wait` process instead.
