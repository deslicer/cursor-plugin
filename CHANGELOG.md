# Changelog

## Unreleased

- Public repo created at https://github.com/deslicer/cursor-plugin. `.cursor-plugin/plugin.json` `repository` is set to that URL. Homepage stays https://deslicer.ai.

## 0.2.5

- Bump `.cursor-plugin/plugin.json` and `.cursor-plugin/marketplace.json` (`metadata.version` and `plugins[0].version`) to 0.2.5. Marketplace and README descriptions name Fleet hosts and apps.
- `deslicer-fleet`, `/deslicer-fleet`, COMMANDS.md, and the fleet rule cover `fleet hosts list`, `fleet hosts show`, `fleet hosts status`, and `fleet hosts shc` as well as apps. `--host-id` comes from `fleet hosts list`.
- `deslicer-cli` names Fleet hosts and apps, confirms `fleet hosts list` in schema, and keeps Fleet/advisory/certificate/integration writes dry-run unless `--yes`.
- GDI documents `heavy_forwarder` as an accepted `--parser` alias. Device-session reads still reject a tools token.

## 0.2.4

- Add `deslicer-integration` plus `/deslicer-integration`. Reads need a device session. Enable, disable, and add stay dry-run unless `--yes`.
- Skills distinguish a device session from a tools token, and dry-run writes from `--yes` writes.
- `gdi inspect` reports GDI-required integration coverage. Secret and OAuth setup stay in the UI.
- Released 1.9.1 has none of `gdi`, `fleet`, `advisory`, `certificate`, or `integration`.

## 0.2.3

- Add `deslicer-fleet`, `deslicer-advisory`, and `deslicer-certificate` skills plus matching slash commands.
- COMMANDS.md is regenerated from a 159-command schema. Fleet, advisory, and certificate lists page with `--offset`. GDI lists page with `--cursor`.
- Fleet, advisory, and certificate reads need a device session. Their writes print a local dry-run until `--yes`.
- Released 1.9.1 has `schema` and none of `gdi`, `fleet`, `advisory`, or `certificate`.

## 0.2.2

- `auth login --wait` polls the pending device code stored by `--no-wait` on the same portal. Released 1.9.1 still starts a new code.
- GDI skills stop when `deslicer schema` has no `gdi` commands. Released 1.9.1 cannot run GDI.
- `gdi list` includes client IDs so agents can resume without inventing them.
- Login examples use the compiled default `https://api.deslicer.ai`. `api_url_drift` keeps the saved session.
- GDI stdout is parsed as one JSON document. GDI writes stay human-gated even though `--yes` is no.

## 0.2.1

- Widen `deslicer-gdi` triggers for UF log ingest and guided data ingestion.
- Require a device session for GDI even when a tools token is already set.
- Document that released 1.9.1 has no `gdi` commands.
- Add a `deslicer-gdi` rule so the write guard loads without `.deslicer/` files.

## 0.2.0

- Add the `deslicer-gdi` skill and `/deslicer-gdi` command for durable UF file onboarding through `deslicer gdi`.
- Point `deslicer-cli` at sibling plugin skills and the CLI install docs URL.

## 0.1.9

- The compiled CLI default API origin is `https://deslicer.ai`.

## 0.1.8

- Add the plugin logo at `assets/icon.png`.

## 0.1.7

- `deslicer-cli` points at `COMMANDS.md`, the full schema index plus the ops probe and the writes schema used to mark as reads.

## 0.1.6

- A missing environment file from `inventory validate` is exit 2 `usage.invalid_input`.
- Exit 15 no longer tells you to pass the API URL again.

## 0.1.5

- On ops.deslicer.show, exit 15 is a missing route. Do not log in again. `agent list` and `change validate --report-only` succeed there.
- A missing environment file from `inventory validate` is exit 1 `error.other` with no JSON report.

## 0.1.4

- Match the CLI fixes: `--wait` resumes a stored device code, `change status` includes lifecycle `status`, and a device-session git plan is exit 7.

## 0.1.3

- Device login is one `auth login --wait` process. A later `--wait` cannot finish the previous code.
- Read lifecycle `status` from `change show`. `change status` is rollout progress.
- `api_url_drift` means the default URL differs from the saved session. Commands still use that session.
- A device session cannot `change plan` a git compile. Exit 1 `auth.oidc` is not a failed login.

## 0.1.2

- Add `deslicer-install`, `/deslicer-install`, and `/deslicer-update`. Install and update follow the machine: Homebrew, the release script, cargo, or the Windows zip.

## 0.1.1

- Add `deslicer-getting-started` and `/deslicer-login` so first run checks the binary and completes device login through the CLI.

## 0.1.0

- Package the CLI agent skills for Cursor: `deslicer-cli`, `deslicer-repo-setup`, and `deslicer-cli-propose-inspect`.
- Teach current CLI output (`-o json`, `group list`) instead of `--log-format` and `groups list`.
- Leave MCP out. The CLI `schema` command is the contract an external adapter would generate from later.
