---
name: enterprise-api-mcp-setup
description: |
    Use when the user wants to set up, configure or connect Uphold Enterprise API access:
    "set up Uphold Enterprise API", "configure my credentials", "add my sandbox client ID and secret",
    "why can't it call the API", "which profiles do I have", "migrate my Uphold config", or when a
    tool says there is no configuration, no credentials, an unknown profile or an old config format.
    Walks the user through creating or migrating config.json for the Uphold Enterprise API server.
    The documentation side needs no setup.
---

# Set up Uphold Enterprise API

The server reads its credentials from a `config.json` file on the user's machine. They are never
passed through the chat, the plugin settings or environment variables. Documentation questions need
no setup at all; only actions against the sandbox need it. The server itself must be installed first: see step 0.

## Rule: secrets stay out of the chat

Never ask the user to paste a client secret or bearer token into the conversation, and never
repeat one back if they do (tell them to rotate it). The user types it into the file themselves.
The one exception is `create_oauth2_token`, which returns the access token it mints unmasked on a profile that sets
`"readOnly": false` and has every `url` on a sandbox host (one whose name has `sandbox` as a whole dot-separated part,
such as `api.enterprise.sandbox.uphold.com`) or a loopback host (`localhost`, `127.0.0.1` or `[::1]`). On any other
profile it returns the token masked, and a read-only profile refuses it. When the token is unmasked it can appear in the
chat: do not repeat it, and tell the user to rotate it if it has leaked. Every other result is masked.

## 0. Is the server installed?

The skills can be installed without the server (`npx skills add` installs skills only). If no tools from the
`uphold-enterprise-api-mcp` server are available at all, the server is either not installed or installed but not
running, and there are no profiles to check yet. Tell the two apart before changing anything: ask the user, or look at
the client's MCP configuration or its server list (in Claude Code, `/mcp`).

- **An entry for `uphold-enterprise-api-mcp` already exists** (the plugin is installed, or the client config has it):
  the server failed to start or the connection is stale. Do not add a second entry. Go to step 3: restart or reconnect,
  and check Node 24 or newer on the `PATH` the client uses.
- **There is no entry:** have the user add the server to their MCP client as below, then continue.

- **Claude Code:** install the plugin, which starts the server for them. In a terminal, run
  `claude plugin marketplace add uphold/agentic-tools`, then `claude plugin install enterprise-api-mcp@uphold`.
- **The Claude desktop app:** it has no `claude` command. In the app, open **Customize > Plugins**, add the marketplace
  from GitHub (`uphold/agentic-tools`) if it is not listed, and install **Uphold Enterprise API**. If the app does not
  offer the plugin, or no tools from it appear after the app is reopened, add the server as an MCP server with the
  configuration for Cursor and Claude Desktop below.
- **Any other MCP client** (Cursor, VS Code, Codex and so on): add the server to the client's MCP configuration. The
  package is `@uphold/enterprise-api-mcp` on npm; the user takes the newest stable version, the one its npm page shows
  as `latest`, and pins it exactly, never a floating tag such as `latest` or `beta`, because the server reads their
  client secret. Prereleases are published under their identifier tag (for example, `alpha` or `beta`): pin one only when the user asks for it. The file and
  its shape depend on the
  client, so use the one that matches:

    - Cursor and Claude Desktop, `mcpServers` in JSON:

        ```json
        {
            "mcpServers": {
                "uphold-enterprise-api-mcp": {
                    "command": "npx",
                    "args": ["-y", "@uphold/enterprise-api-mcp@<version>"]
                }
            }
        }
        ```

    - VS Code, `.vscode/mcp.json`, uses `servers` and a `type`:

        ```json
        {
            "servers": {
                "uphold-enterprise-api-mcp": {
                    "type": "stdio",
                    "command": "npx",
                    "args": ["-y", "@uphold/enterprise-api-mcp@<version>"]
                }
            }
        }
        ```

    - Codex, `~/.codex/config.toml`, uses TOML:

        ```toml
        [mcp_servers.uphold-enterprise-api-mcp]
        command = "npx"
        args = ["-y", "@uphold/enterprise-api-mcp@<version>"]
        ```

Either way it needs Node 24 or newer on the `PATH` the client uses (see step 3; an absolute path to `npx` alone is not enough, because `npx` finds `node` through `PATH`), and the user must restart or reload the
client afterwards (see step 3 for how). Then go to step 1.

## 1. Check what is configured

Call `list_profiles` (never show this name to the user). It needs no credentials.

- It returns profiles: say which exist, which is active, which APIs each has (`core`, `onOffRamp`) and whether each is
  `readOnly`. If the user only wanted to know their profiles, stop here.
  If it says the active name is not configured (`activeConfigured` is false) and `disabled` has no entry for that
  name, the other profiles are fine: tell the user to name one of the listed profiles in the request, or to rename or
  copy one of them to `default` in `config.json`. Do not suggest `UPHOLD_PROFILE`: the plugin's server entry does not
  set it, so it reaches the server only when the client was started from a shell that exports it, and never from the
  desktop app. Do not send them to step 2 for this.
  If the active name is in `disabled`, it is configured but broken: do not suggest renaming another profile. Go to the
  next bullet and fix the field the `disabled` entry names.
- A profile listed with an error is disabled; every other profile still works. Read the error to the user (it names the
  profile and the field: a `url` that is not `https` or does not end in `/core` or `/on-off-ramp`, missing auth, or an
  unknown key such as a misspelt field) and have them fix that field, then go to step 3.
- The error says the file or a profile "uses the old config format": go to "Migrating the config".
- It returns an error that says there is no configuration or no profiles: go to step 2.
- A `readOnly` profile is read-only: the server refuses every mutating call on it. That is by
  design and cannot be lifted from the chat; it needs an edit to `config.json`.

## 2. Create `config.json`

The file is `~/.config/uphold-enterprise-api-mcp/config.json`, unless the user starts the server
with `UPHOLD_CONFIG_FILE` pointing somewhere else. On macOS and Linux, have the user create the file readable only by
them first, before any secret goes into it, so no other user of the machine can read it in between (adjust the path when
`UPHOLD_CONFIG_FILE` is set):

```sh
mkdir -p -m 700 ~/.config/uphold-enterprise-api-mcp
(umask 077 && touch ~/.config/uphold-enterprise-api-mcp/config.json)
chmod 600 ~/.config/uphold-enterprise-api-mcp/config.json
```

The `chmod` also covers a file that existed already. Then show this template and have the user open the file in their
editor, paste it and fill in their own values:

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

Explain only what they need:

- A profile has an `auth` block and one block per API it uses: `core` and `onOffRamp`. Each block's `url` is the full
  address of the API over `https`, ending exactly in `/core` or `/on-off-ramp`, with no query and no user name or
  password (plain `http` is accepted only for `localhost`, `127.0.0.1` and `[::1]`). The sandbox and production serve
  both APIs from one host, so both urls share it. Some other environments serve the On/Off-ramp API from its own host:
  then each `url` has its own host.
- A profile needs at least one API block. A call to an API the profile has no block for is refused, with a message that
  names the missing block. Client credentials need a `core` block, because the token endpoint is `core.url` plus
  `/oauth2/token`.
- Auth, inside `auth`, is a `bearerToken` on its own (used as is) or both `clientId` and `clientSecret` (refreshed
  automatically; a 401 refreshes once), one method per profile. `userIp` is optional and defaults to `1.2.3.4`; it is sent
  as `X-Uphold-User-Ip`.
- There is no shared block: each profile is self-contained, so repeat `auth` in every profile that uses it. More profiles
  go under `profiles`, for example `live`, and any request can name one ("list assets on `live`").
- `readOnly: true` makes a profile read-only: every call that changes data is refused, and there is no override from the
  chat. Absent means writable, and `"readOnly": false` confirms it. It is never guessed from the url. When a profile
  with no `readOnly` setting has any `url` on a host that is neither a sandbox host nor a loopback host, the server warns
  at startup and refuses the sandbox-only test tools on it (`simulate_bank_deposit`, `simulate_crypto_deposit`,
  `simulate_card_deposit`, `skip_assets_cooldowns`, `setup_eur_user`, `setup_gbp_user`, `create_and_kyc_user`,
  `complete_kyc`, `upload_file`, `set_kyb_associated_person_identity_outcome`, `set_kyb_associated_person_proof_of_address_outcome`,
  `set_kyb_attestation_state`); every other tool still runs. One such `url` is enough, so a split-host profile refuses
  them too, and the refusal names the host. Recommend `"readOnly": true` for anything that points at live data, and a
  sandbox profile first. For a test environment whose host is neither a sandbox nor a loopback host and that needs these tools,
  recommend `"readOnly": false`, then a restart. A `readOnly` value that is not `true` or `false` is treated as `true`,
  with a warning.
- A request with no profile name uses the profile called `default`. To change which profile that is, rename or copy a
  profile to `default`.
- Profile entries accept only the fields above. A mistake in one profile (an unknown or misspelt key, a `url` that is not
  `https` or does not end in its segment, missing auth) disables only that profile; the others still load. A misspelt
  read-only key (`readonly`, `read_only`) disables its profile, and at the top level it stops the whole file, as do invalid
  JSON and a top-level `shared`. Keys starting with `_` are comments and are ignored, inside `auth`, `core` and `onOffRamp`
  too.
- On macOS and Linux the file stays `600` (the commands above set it), because the server warns when others can read it.
  Never suggest saving secrets first and running `chmod` afterwards.

If the user does not have sandbox credentials, answer with the `enterprise-api-docs` skill rather
than from memory.

Do not create or overwrite the file yourself. If the user asks you to, write the template with the
placeholder values only, never overwrite a file that exists, and tell them to fill in the secret.

## 3. Reload and verify

The server reads the file when it starts. If the server does not start at all, or no tools appear, the cause is
usually Node: check for Node 24 or newer on the `PATH` the app uses before anything else. Do not start step 2 for that. After saving, the user restarts it: in Claude Code run
`/mcp` and reconnect `uphold-enterprise-api-mcp`; in the Claude desktop app, quit and reopen the
app; in any other client, restart it or reload its MCP servers. Then call `list_profiles` again and confirm each profile appears with the APIs you expect (`core`, `onOffRamp`) and the
right `readOnly` setting.

If it still fails, read the error text rather than guessing. The usual causes are invalid JSON, a
`core` or `onOffRamp` `url` that is not `https` or does not end in `/core` or `/on-off-ramp`, a misplaced or misspelt
`readOnly` key (it goes inside the profile, spelt `readOnly`), a file still in the old format (see "Migrating the
config"), or a `node` older than 24 on the `PATH` the app uses (desktop apps often do not inherit the shell `PATH`).

When the server never starts (in Claude Code, `/mcp` shows `Failed to connect` and no tools appear), have the user run
the server's command in a terminal, `npx -y @uphold/enterprise-api-mcp@<version>` with the version their plugin or
configuration pins, and read the error with them. An npm `ETARGET` / `No matching version found` error with a date in
it means their npm refuses packages published too recently (`min-release-age` or `before` in `.npmrc`). That setting
protects them: do not tell them to turn it off. With `min-release-age`, they wait until the release is old enough. With
`before`, the cutoff is a fixed date and waiting does not help: they ask whoever manages the setting for an approved
version or a later cutoff.

To update, the user changes the version deliberately: in Claude Code, `claude plugin marketplace update uphold`, then
`claude plugin update enterprise-api-mcp@uphold`; in the desktop app, **Customize > Plugins**; in any other client, the
pinned version in its MCP configuration. Then restart as above.

## Migrating the config

The structure of `config.json` changed, and a file in the old format no longer loads: the server disables each old
profile (or the whole file, when it has a top-level `shared`) with a message that says so. Use this section when the user
asks to migrate, or when the error says "old config format".

**Recognise an old file** by any of: a top-level `shared`; a profile with `baseUrl`, `onOffRampBaseUrl` or `environment`;
a profile with `clientId`, `clientSecret`, `bearerToken` or `userIp` directly in it (not inside `auth`).

**Move each old key** like this:

| Old                                                                                          | New                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| -------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `"baseUrl": "https://H"`                                                                     | `"core": { "url": "https://H/core" }`, and also `"onOffRamp": { "url": "https://H/on-off-ramp" }` when the same host served both APIs (it did, unless the profile had `onOffRampBaseUrl`)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `"onOffRampBaseUrl": "https://R"`                                                            | `"onOffRamp": { "url": "https://R/on-off-ramp" }` (and `baseUrl` becomes only `core.url`: `https://H/core`)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `clientId`, `clientSecret`, `bearerToken`, `userIp`                                          | The same keys inside the profile's `auth`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `shared` values                                                                              | Copied into every profile's `auth`, then delete `shared`. Resolve them as the old server did: a profile's own value won; the missing half of a client pair came from `shared`; a shared `bearerToken` was never used with a profile that set client credentials; a profile with no auth of its own, when `shared` had both a `bearerToken` and a client pair, used the token for API calls and the pair for `create_oauth2_token`, and a profile now uses one method: give it only the `bearerToken`, and if it is writable and the user uses `create_oauth2_token` with it, add a second profile with the same API blocks and `readOnly` and only the client pair in its `auth`. |
| `"environment"` with any other value: `"production"`, `"prod"`, `"Production"`, a non-string | `"readOnly": true`. The old server guarded every string except exactly `"sandbox"`, and a value that was not a string disabled the profile, so do not drop the marker                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `"environment": "sandbox"` (exactly this value)                                              | Delete the key. Optionally `"readOnly": false`: on a sandbox or loopback host it keeps `create_oauth2_token` returning its token unmasked, as the sandbox marker did; on any other host it silences the startup warning and lifts the refusal of the sandbox-only test tools, and the token stays masked                                                                                                                                                                                                                                                                                                                                                                          |

**Steps for Claude:**

1. Read the old file's structure only: the keys, the hosts and which profile has which auth fields. Never echo a secret
   back into the conversation, and do not quote the old file. Do not `cat` or `Read` it. This `jq` program prints the
   shape of the file and never an input string: a url on an `uphold.com` host or a loopback host (`localhost`,
   `127.0.0.1`, `[::1]`) is cut to scheme, host and port (no user info, path or query); any other url becomes
   `other sandbox host` (a dot-separated part of its host is `sandbox`) or `other host`, so a value pasted into the wrong
   field never reaches the chat; `environment` becomes `sandbox` (that exact value) or `guarded` (any other value or type: the old server treated any
   other string as production and disabled a profile whose value was not a string, so it migrates to `readOnly: true`),
   and every other field becomes `set`, `empty` or its
   JSON type. The whole projection is inside one `try`, so a value of an unexpected type (a string where `profiles` should
   be an object, say) gives the constant `unexpected structure` and not jq's own error, which quotes a preview of the
   value; `2>/dev/null` drops what jq prints on stderr, such as a parse error. Run it with the path of the file as the
   last argument:

    ```sh
    jq 'def origin: (capture("^(?<s>https?://)(?:[^/?#]*@)?(?<h>\\[[0-9A-Fa-f:]+\\]|[A-Za-z0-9.-]+)(?::(?<p>[0-9]+))?/?$")
            | (.h | ascii_downcase) as $h
            | if ($h | test("^(localhost|127\\.0\\.0\\.1|\\[::1\\])$|(^|\\.)uphold\\.com$")) then .s + $h + (if .p then ":" + .p else "" end)
              elif ($h | split(".") | any(.[]; . == "sandbox")) then "other sandbox host"
              else "other host" end) // "invalid";
        def marker: if . == "sandbox" then "sandbox" else "guarded" end;
        def kind: if type == "string" then (if . == "" then "empty" else "set" end) else type end;
        def shape: if type == "object" then with_entries(
            if .key == "baseUrl" or .key == "onOffRampBaseUrl" then .value |= (if type == "string" then (try origin catch "invalid") else type end)
            elif .key == "environment" then .value |= marker
            else .value |= kind end) else type end;
        try { topLevelKeys: keys, shared: (.shared | shape?), profiles: ((.profiles // {}) | map_values(shape)) }
        catch "unexpected structure"' ~/.config/uphold-enterprise-api-mcp/config.json 2>/dev/null
    ```

    If `jq` is missing, it prints nothing or `unexpected structure`, the file is not valid JSON or you cannot read it, ask the user to describe the profiles instead:
    for each url, whether it is the Uphold sandbox, Uphold production, a loopback host or another host (the kind only), which auth fields (`clientId`, `clientSecret`, `bearerToken`) `shared` and each profile set (the
    names only), and for each profile whether `environment` is absent, exactly `"sandbox"`, or another value or type.
    Ask only for that category, never the value. An absent `environment` left the profile writable with its
    `create_oauth2_token` token masked, so the migration adds no `readOnly` setting to it, and the profile stays writable. On a host that is neither a sandbox nor a loopback host the server now also refuses the sandbox-only test tools on it: add `"readOnly": false` when that host is a test environment that needs them. `"readOnly": false` also unmasks that token on a sandbox or loopback host, and `"readOnly": true` is only for another value or
    type. Recommending `"readOnly": true` for a profile on a live host is a separate step, after the migration.

2. Work out each profile's new structure from the table. Use placeholders for every secret (`your-client-id`,
   `your-client-secret`, `your-bearer-token`) and keep the user's profile names. Keep a host the program printed; for
   `other host` or `other sandbox host` write a placeholder (`<your-core-host>`, `<your-on-off-ramp-host>`) and tell the
   user to put their own host there when they copy their secrets across. Never ask them to paste that host in the chat.
3. Show the new structure in the chat, with placeholders only. The rule at the top still holds: do not create or
   overwrite the existing file. Only if the user explicitly asks you to write it, and only to a path that does not exist
   yet (for example `config.new.json` beside the old file), write the placeholder version there. Never put a real secret
   in what you write.
4. Tell the user to create the new file readable only by them, the same way as in step 2 (`umask 077` and `touch`, then
   `chmod 600`), before copying any secret into it. Then tell them to copy their secrets across into the new file, and to copy the top-level `mode` and `logs` from the old
   file unchanged when it has them: their format did not change, a lost `"mode": "explain"` starts the server in
   `execute`, and a lost `logs` turns request logging off. Then tell them to replace the old file with the new one
   (keeping the old one until it works), check that it is still `600`, and restart the server as in step 3: in Claude Code run
   `/mcp` and reconnect `uphold-enterprise-api-mcp`; in the Claude desktop app, quit and reopen the app; in any other
   client, restart it or reload its MCP servers.
5. Call `list_profiles` and confirm each profile shows its APIs (`core`, `onOffRamp`) and the `readOnly` setting you
   intended. Read any remaining error to the user: it names the profile and the field.

A worked example, with placeholders only. Before:

```json
{
    "shared": {
        "clientId": "your-client-id",
        "clientSecret": "your-client-secret",
        "userIp": "1.2.3.4"
    },
    "profiles": {
        "default": {
            "baseUrl": "https://api.enterprise.sandbox.uphold.com",
            "environment": "sandbox"
        },
        "dev": {
            "baseUrl": "https://<your-core-host>",
            "onOffRampBaseUrl": "https://<your-on-off-ramp-host>",
            "bearerToken": "your-bearer-token",
            "environment": "sandbox"
        },
        "live": {
            "baseUrl": "https://api.enterprise.sandbox.uphold.com",
            "clientId": "your-live-client-id",
            "environment": "production"
        }
    }
}
```

After. `default` gets the shared client pair in `auth`; `dev` keeps its own bearer token, and the shared pair is not copied
into it because its own method won; `live` takes its own `clientId` and the shared `clientSecret`, as the old server
resolved them, and `readOnly` replaces `production`:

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
        },
        "dev": {
            "auth": {
                "bearerToken": "your-bearer-token",
                "userIp": "1.2.3.4"
            },
            "core": { "url": "https://<your-core-host>/core" },
            "onOffRamp": { "url": "https://<your-on-off-ramp-host>/on-off-ramp" }
        },
        "live": {
            "auth": {
                "clientId": "your-live-client-id",
                "clientSecret": "your-client-secret",
                "userIp": "1.2.3.4"
            },
            "core": { "url": "https://api.enterprise.sandbox.uphold.com/core" },
            "onOffRamp": { "url": "https://api.enterprise.sandbox.uphold.com/on-off-ramp" },
            "readOnly": true
        }
    }
}
```

## 4. Optional: a request log

Mention once, after the profiles work, that the server can keep a log of its HTTP calls, and that this is off by default
and entirely the user's choice. Do not turn it on for them and do not pick a directory: the user names it. Describe the
defaults as they are: bodies and headers are redacted (`redact: "strict"`), and files older than 14 days are removed
(`retentionDays: 14`). Two overrides weaken that and only the user can choose them: `redact: "secrets"` keeps personal data
visible, `redact: "off"` leaves bodies, URLs and other headers unredacted (credential headers such as `Authorization` and `Cookie` are still redacted), and `retentionDays: 0` keeps files forever. Do not promise that the files are
private: the server creates new log files owner-only and a new directory `0700`, but it does not change an existing
directory, and it warns when one is open to other users. If they want it, have them add a `logs` block to `config.json`
with a directory they choose, then restart as in step 3:

```json
{
    "logs": { "dir": "~/.uphold-logs" }
}
```

If a call that asked for logging says that logging is off, offer this step. The other options go inside `logs`:

- `dir`: where to write (required to turn logging on). Supports `~` and `~/…`, not `~user`. Without it nothing is logged, even with `verbose: true`.
- `verbose`: `true` logs every call; `false` (default) logs only calls that ask for it.
- `redact`: `"strict"` (default) redacts secrets and personal data; `"secrets"` keeps personal data visible and still redacts secrets; `"off"` leaves bodies, URLs and other headers unredacted, but credential headers such as `Authorization` and `Cookie` are always redacted. Only the user may choose the last two. An invalid value disables logging rather than being read as `"off"`.
- `maxBodyLength`: characters kept per body. Default 4000.
- `retentionDays`: on the first log write after the server starts, files older than this are removed; files that age past it while the server keeps running stay until the next restart. Default 14; `0` keeps them forever.
- `maxFileBytes`: size at which a day's file rotates to a new one. Default 8 MiB (8388608).

## 5. Never disclose this server's own tool names

Tool names belong to this connection only. Do not write any of them in what you say to the user,
including `list_profiles`: say "check which profiles are configured" instead. Describe REST calls,
files and settings, not tools.
