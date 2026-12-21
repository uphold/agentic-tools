# Uphold Enterprise API for Claude

Claude plugin for the Uphold Enterprise API. It gives Claude two things:

- **Sandbox actions**: create users, complete KYC, fund accounts, get quotes and make transactions, from one prompt.
- **Documentation**: answers about endpoints, flows and errors, grounded in the Enterprise API docs. This needs no
  credentials.

## Install

### Claude Code

In a terminal:

```bash
claude plugin marketplace add uphold/agentic-tools
claude plugin install enterprise-api-mcp@uphold
```

### The Claude desktop app

Open **Customize > Plugins**, add the marketplace from GitHub (`uphold/agentic-tools`)
if it is not listed, and install **Uphold Enterprise API**. If no Uphold Enterprise API tools appear after you quit and
reopen the app, add the server with the `mcpServers` entry under "Any MCP client" below instead.

### Skills only (`skills.sh`, Codex)

```bash
npx skills add uphold/agentic-tools
```

The skills guide the agent but do not contain the server: they need the MCP server below as well.

### Any MCP client (Cursor, Claude Desktop, VS Code, Codex)

Add the server to your client's MCP configuration. The server is published on npm as `@uphold/enterprise-api-mcp`. Cursor and Claude Desktop use this `mcpServers` entry:

```json
{
    "mcpServers": {
        "uphold-enterprise-api-mcp": {
            "command": "npx",
            "args": ["-y", "@uphold/enterprise-api-mcp@1.0.0"]
        }
    }
}
```

VS Code (`.vscode/mcp.json`, or **MCP: Open User Configuration**) uses `servers`, not `mcpServers`:

```json
{
    "servers": {
        "uphold-enterprise-api-mcp": {
            "type": "stdio",
            "command": "npx",
            "args": ["-y", "@uphold/enterprise-api-mcp@1.0.0"]
        }
    }
}
```

Codex (`~/.codex/config.toml`) uses TOML:

```toml
[mcp_servers.uphold-enterprise-api-mcp]
command = "npx"
args = ["-y", "@uphold/enterprise-api-mcp@1.0.0"]
```

The version is pinned on purpose: the server reads your client secret, so a floating tag could run an unreviewed
prerelease. Change it deliberately when you upgrade. Desktop clients often do not inherit your shell's `PATH`: if the
client cannot find Node 24 or newer, configure the server's `PATH` to start with the directory containing the
`node` and `npx` binaries for Node 24 or newer. On Unix-like systems, an absolute `npx` path alone still resolves `node` from `PATH`.

## Update

A new release does not reach you on its own: update deliberately, then restart the server.

- **Claude Code:** run `claude plugin marketplace update uphold`, then `claude plugin update enterprise-api-mcp@uphold`,
  and start a new session (or run `/mcp` and reconnect).
- **The Claude desktop app:** update **Uphold Enterprise API** in **Customize > Plugins**, then quit and reopen the app.
- **Any other MCP client:** change the pinned version in your MCP configuration and restart the client. The versions are
  listed in the **Versions** tab of the npm page. Stable releases are published under the `latest` tag; prereleases are
  published under their identifier tag (for example, `alpha` or `beta`), so pin one only on purpose.
- **Skills only:** run `npx skills update`.

What changed in each release is in `CHANGELOG.md` of the package.

## What you get

| Piece                            | Purpose                                                                            |
| -------------------------------- | ---------------------------------------------------------------------------------- |
| MCP server                       | The sandbox and documentation tools. Starts with `npx` when the plugin is enabled. |
| `enterprise-api-docs` skill      | Answers Enterprise API questions from the documentation, not from memory.          |
| `enterprise-api-mcp-setup` skill | Walks you through creating the credentials file.                                   |

## Requirements

- **Node.js 24 or newer** on the `PATH` that Claude uses. Desktop apps often do not inherit your shell's `PATH`. If the
  server does not start, install Node 24 or newer where the app can find it, or ask Claude to run the setup skill and check.
- Sandbox credentials from Uphold, for sandbox actions only.

## Set up credentials

Credentials are never entered in the chat or in the plugin settings. They live in a file on your machine:

1. Ask Claude: "set up Uphold Enterprise API". The setup skill checks which profiles exist.
2. Create the file readable only by you, before any secret goes into it. On macOS and Linux:

    ```sh
    mkdir -p -m 700 ~/.config/uphold-enterprise-api-mcp
    (umask 077 && touch ~/.config/uphold-enterprise-api-mcp/config.json)
    chmod 600 ~/.config/uphold-enterprise-api-mcp/config.json
    ```

3. Open `~/.config/uphold-enterprise-api-mcp/config.json` in your editor and fill it in:

    ```json
    {
        "profiles": {
            "default": {
                "auth": {
                    "clientId": "your-client-id",
                    "clientSecret": "your-client-secret",
                    "userIp": "1.2.3.4"
                },
                "core": { "url": "https://api.enterprise.sandbox.uphold.com/core" },
                "onOffRamp": { "url": "https://api.enterprise.sandbox.uphold.com/on-off-ramp" }
            }
        }
    }
    ```

4. Restart the server: in Claude Code run `/mcp` and reconnect; in the desktop app, quit and reopen it.
5. Ask Claude to list your profiles. The `default` profile should appear with both of its APIs, `core` and `onOffRamp`.

### Fields

| Field                           | Description                                                                                                                                                            |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `profiles.<name>.auth`          | Required. One auth method per profile: `bearerToken` on its own (used as is), or both `clientId` and `clientSecret` (refreshed automatically; a `401` refreshes once). |
| `profiles.<name>.auth.userIp`   | Sent as `X-Uphold-User-Ip` on every API request. Default `1.2.3.4`.                                                                                                    |
| `profiles.<name>.core.url`      | The Core API, as a full address that ends in `/core`: `https://<your-core-host>/core`. `https` only (plain `http` for `localhost`, `127.0.0.1` and `[::1]`), no query. |
| `profiles.<name>.onOffRamp.url` | The On/Off-ramp API, as a full address that ends in `/on-off-ramp`: `https://<your-on-off-ramp-host>/on-off-ramp`. Same rules as `core.url`.                           |
| `profiles.<name>.readOnly`      | `true` makes the profile read-only. Absent means writable, but the sandbox-only tools are refused on a live host; `false` confirms it.                                 |

Each profile is self-contained: there is no shared block, so repeat `auth` in every profile that uses it. A profile needs
at least one API block, and client credentials need a `core` block, because the token endpoint is `core.url` plus
`/oauth2/token`. A call to an API the profile has no block for is refused, with a message that names the missing block.

Add more profiles under `profiles` (for example `live`). Any request can name one, so one prompt can target another
environment. A request that names no profile uses the profile called `default`, so name the profile in the request
("list assets on `live`"), or rename or copy the profile you use most to `default`. Do not rely on `UPHOLD_PROFILE`
with the plugin: its server entry does not set it, so it reaches the server only when Claude was started from a shell
that exports it, and never from the desktop app.

A profile with a mistake (a `url` that is not `https` or does not end in its API's segment, missing auth, or an unknown
key such as a misspelt field) is disabled on its own, and the other profiles still load. Ask Claude to list your
profiles: a disabled one appears with its error.

## Read-only profiles

A profile with `"readOnly": true` refuses every call that changes data, and says which endpoint it would have hit. Only a
change to `config.json` and a restart can lift that. A profile with no `readOnly` setting is writable, with one exception:
when any of its `url`s is on a host that is neither a sandbox host (one whose name has `sandbox` as a whole dot-separated
part, such as `api.enterprise.sandbox.uphold.com`) nor a loopback host (`localhost`, `127.0.0.1` or `[::1]`), the server
warns at startup and refuses the sandbox-only test actions on it: simulating bank, crypto and card deposits, skipping
the waiting period on new crypto deposits, setting up or verifying test users, uploading test files, and setting the
outcome of test identity, proof-of-address and attestation checks. One such `url` is enough, so a profile with Core on a
sandbox host and On/Off-ramp elsewhere refuses them too, skipping the waiting period included. The refusal names the host.
Every other action still runs.
`"readOnly": false` confirms the profile is meant to write, lifts the refusal and silences the warning: add it, then
restart the server, for a test environment whose host is neither a sandbox nor a loopback host. Mark any profile that points at live
data `"readOnly": true`.

The action that creates an access token returns that token unmasked only on a profile that sets `"readOnly": false` and
has every `url` on a sandbox or loopback host, so that token can appear in the chat. On any other profile the token is
masked like every other result, and a read-only profile refuses it.

## Migrating the config

The `config.json` structure changed, and a file in the old format no longer loads: each of its profiles is refused with a
message that points here. You have an old file if it has a top-level `shared`, or a profile with `baseUrl`,
`onOffRampBaseUrl`, `environment` or its own `clientId`, `clientSecret`, `bearerToken` or `userIp`. Ask Claude to "migrate
my Uphold config": the `enterprise-api-mcp-setup` skill reads the structure of the old file, never your secrets, and
writes the new structure for you to copy your secrets into. The table of what each old key becomes (urls, `auth`,
`shared`, `environment`) is in "Migrating from the old format" in `docs/configuration.md` of the
package.

## Usage modes

| Mode                | Behaviour                                                                                   |
| ------------------- | ------------------------------------------------------------------------------------------- |
| `execute` (default) | Everything runs.                                                                            |
| `explain`           | Documentation and read-only operations only. Set with `"mode": "explain"` in `config.json`. |

## Troubleshooting

- **No profiles, or "no configuration"**: the file is missing, the path is wrong, or the JSON is invalid. Ask Claude to run
  the setup skill.
- **`Unknown profile`**: the name in the request does not match a profile. Ask Claude to list your profiles to see the valid names, then name one in the request, or rename or copy one to `default` in `config.json` and restart.
- **A profile is missing or shows an error**: that profile has a mistake in `config.json`, and the error says which. The
  other profiles keep working. Fix the field and restart.
- **The server does not appear, or shows `Failed to connect`**: run the server's command in a terminal,
  `npx -y @uphold/enterprise-api-mcp@<version>` with the version your plugin or MCP configuration pins, to see the real
  error. The usual causes are a Node older than 24 on the path the app uses, and an npm setting that refuses packages
  published too recently (`min-release-age` or `before` in your `.npmrc`): npm then answers `ETARGET` / `No matching
  version found`. Do not turn the setting off. With `min-release-age`, wait until the release is old enough, then
  restart the app. With `before`, the cutoff is a fixed date, so waiting does not help: ask whoever manages the setting
  for an approved version or a later cutoff.
- **A profile says it uses the old config format**: see "Migrating the config" above.
- **Calls return 401**: the client ID or secret is wrong, or the token expired. Check the values in `config.json`.

## More

- [Uphold developer documentation](https://developer.uphold.com): public Enterprise API guides and reference.
- [`@uphold/enterprise-api-mcp` on npm](https://www.npmjs.com/package/@uphold/enterprise-api-mcp): the server, its documentation and its changelog.
