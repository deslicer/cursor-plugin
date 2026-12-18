# Deslicer

Cursor plugin that drives the [deslicer CLI](https://github.com/deslicer/cli) for Splunk change plans, durable UF file onboarding (`deslicer gdi`), Fleet hosts and apps, security advisories, certificate inventory, and tenant integrations. The agent shells out to the `deslicer` binary. It does not reimplement the API. GDI, Fleet, advisory, certificate, and integration commands need a device session and a binary whose `deslicer schema` lists those paths. A tools token is the wrong plane.

## Install

### Marketplace

1. Open **Customize** in the Cursor sidebar and search for **Deslicer**, or browse the [Cursor Marketplace](https://cursor.com/marketplace).
2. Select **Install** and choose a user or project scope.
3. Enable **Deslicer** in Customize if it is not already on.

Marketplace listings are reviewed before they are published. After a listing is live, install from Customize or the marketplace page.

### Local development

This copy lives at `~/.cursor/plugins/local/deslicer/`. Cursor loads that folder when local plugin imports are allowed. Restart Cursor or run **Developer: Reload Window**, then enable **Deslicer** in Customize if it is not already on.

On Teams and Enterprise plans, admins control local plugin imports under **Dashboard → Settings → Marketplace and plugins**.

The binary is separate from this plugin. `/deslicer-install` picks a channel from the machine: Homebrew on macOS when `brew` is present, the GitHub release script on macOS or Linux, cargo when asked, and the release `.zip` on Windows. `/deslicer-update` stays on that same channel (`brew upgrade`, `cargo install --force`, or `deslicer update`).

## Update the plugin

Plugin files and the CLI binary update on separate paths. `/deslicer-update` updates the `deslicer` binary on the channel it was installed with.

A marketplace install picks up a new plugin version after the publisher ships it and Cursor finishes review. Cursor reviews each marketplace update before it reaches installed copies.

A local plugin at `~/.cursor/plugins/local/deslicer/` stays on the files in that folder. Replace those files, then restart Cursor or run **Developer: Reload Window**.

Release notes live in [CHANGELOG.md](CHANGELOG.md).

## What the agent does

| Skill | Use it for |
| --- | --- |
| `deslicer-install` | Install or update the binary for this OS and channel |
| `deslicer-getting-started` | Finish device login after the binary is on `PATH` |
| `deslicer-cli` | Every `deslicer` invocation: JSON, exit codes, auth, and the change loop |
| `deslicer-repo-setup` | Git, `deslicer init`, CI credentials, and first push |
| `deslicer-cli-propose-inspect` | Create or inspect a plan, then stop for a human |
| `deslicer-gdi` | Inspect or continue durable UF file onboarding through `deslicer gdi` |
| `deslicer-fleet` | List Fleet hosts and apps, registry, Git sources, updates, and drift |
| `deslicer-advisory` | Read advisory exposure and preview remediations |
| `deslicer-certificate` | List certificates and preview deploy plans |
| `deslicer-integration` | List, validate, and manage tenant integrations |

`/deslicer-install` and `/deslicer-update` manage the binary. `/deslicer-login` checks the session. If you are logged out it starts device login with `--no-wait`, shows the code, and after you approve runs `--wait` on the same portal. `/deslicer` lists or inspects plans only after that. `/deslicer-gdi` inspects GDI intake on a binary whose `schema` lists `gdi`. `/deslicer-fleet`, `/deslicer-advisory`, `/deslicer-certificate`, and `/deslicer-integration` do the matching reads. Approve, deploy, verify, GDI writes, integration writes, and `--yes` still need an explicit request in the current turn. Writes marked `requires_yes` print a dry-run until `--yes`.

`change show` and `change status` both include lifecycle `status`. `progress_status` is rollout progress. On ops.deslicer.show, exit 15 means that host has no route: `routine`, `model`, `skill`, `billing`, `license`, `model byok`, `org roles`, `org teams`, `catalog`, `cloud stack`, `inventory apps`, `remediate analyse`, and `change jobs`. `change list`, `change show`, `change status`, `group list`, `inventory list`, `enroll list`, `agent list`, and `doctor` succeed.

A rule on `.deslicer/**` points the agent at the same contract when Deslicer config is in scope. The `deslicer-gdi` rule covers UF file onboarding when no Deslicer config is present. The `deslicer-fleet` rule covers Fleet, advisory, and certificate reads and keeps `--yes` gated. The `deslicer-integration` rule covers integration reads and keeps enable, disable, and add dry-run unless the latest message names `--yes`.

## Why auth is not an MCP server

Sign-in stays on the CLI. `deslicer auth login --no-wait` prints a device code and stores it. `auth login --wait` on the same portal polls that stored code. Released 1.9.1 cannot resume a pending code and has no `gdi` commands. The session is stored in the OS keyring. A local MCP that shells out to the same binary would still need the binary, would not add Cursor's Connect button, and would keep a second copy of every command next to `deslicer schema`.

Cursor's Connect button is for an HTTP MCP server with OAuth, which is what Relay uses. That is a different product. This plugin does not ship an MCP server.

Relay is a different product. Its board stays on the Deslicer Relay plugin.
