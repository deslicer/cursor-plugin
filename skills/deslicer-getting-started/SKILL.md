---
name: deslicer-getting-started
description: Get a user from no Deslicer CLI to a logged-in session. Use when the user wants to sign in, connect Cursor, or start using Deslicer for the first time. Install and update belong to deslicer-install.
---

# Getting started

The binary holds the session. Do not invent a token, open a browser, or call the Observer HTTP API.

## 1. Binary

Follow the `deslicer-install` skill. It picks Homebrew, the release script, cargo, or the Windows zip from the machine. Do not assume Homebrew.

Do not continue until `deslicer --version` exits 0 and `type -a deslicer` shows the binary you installed. For GDI, Fleet, advisories, certificates, or integrations, also require the matching `deslicer schema --command` path on that same binary. Released 1.9.1 has none of those commands.

## 2. Who is logged in

```bash
deslicer -o json --no-input auth whoami
deslicer -o json --no-input auth status
```

`whoami` exits 4 when nobody is logged in. `auth status` exits 0 even when logged out; use it for the API origin, not as proof of access.

If `api_url_drift` is true, keep the saved session and pass `--deslicer-api-url` from `session_deslicer_api_url`. Do not log in again only because the CLI default differs. One origin per shell. Never print `DESLICER_API_TOKEN` or the keyring session.

| How they are running | What to do |
| --- | --- |
| Both `OBSERVER_API_URL` and `DESLICER_API_TOKEN` are already set | Skip device login only for tools-token workflows. GDI, Fleet, advisory, certificate, and integration still need a device session on `--deslicer-api-url`. |
| A person at a browser | Device login below. You cannot approve the code. |
| CI | Do not start device login. The runner needs OIDC or both env vars above. |

## 3. Device login

```bash
deslicer -o json --no-input --deslicer-api-url https://api.deslicer.ai auth login --no-wait
```

Use the portal the user named. The compiled CLI default is `https://api.deslicer.ai`. HTTP 503 or 429 is retryable (exit 10 or 9). Show `user_code`, `verification_uri`, and `verification_uri_complete`, then stop. Do not open the URL.

A GDI-capable binary stores the device code for that API URL. When the user says they approved it, poll that same code:

```bash
deslicer -o json --no-input --deslicer-api-url URL auth login --wait
```

`--wait` starts a new code only when no pending code is stored for that URL. Released 1.9.1 does not store the pending code. When it exits 0, run:

```bash
deslicer -o json --no-input --deslicer-api-url URL auth whoami
deslicer -o json --no-input --deslicer-api-url URL auth status
```

`whoami` does not include the portal. `auth status` does. `api_url_drift: true` means the default URL differs from the saved session. Commands still use the session portal. Pass `--deslicer-api-url` from `session_deslicer_api_url` anyway so later commands are explicit. Drift alone is not a logged-out session.

A logged-in `whoami` finishes setup. If `api_url_drift` is true, keep using `session_deslicer_api_url`. Further commands follow the `deslicer-cli` skill. Repository setup is `deslicer-repo-setup`. The first plan is `deslicer-cli-propose-inspect`. File onboarding is `deslicer-gdi`. Fleet hosts and apps are `deslicer-fleet`. Advisories are `deslicer-advisory`. Certificates are `deslicer-certificate`. Integrations are `deslicer-integration`.
