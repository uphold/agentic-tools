# Uphold Agentic Tools

The official Uphold marketplace of plugins and skills for Claude and other AI agents.

Add this marketplace once to discover, install, and update Uphold's agentic tools from one place. No GitHub account is
needed—the repository is public.

| You use                                                           | Start here                                                    |
| ----------------------------------------------------------------- | ------------------------------------------------------------- |
| **Claude Desktop** (no Claude CLI required; Node.js 24+ required) | [Claude Desktop (Guided Setup)](#claude-desktop-guided-setup) |
| **Claude Code** (CLI)                                             | [Claude Code](#claude-code)                                   |
| **Cursor, VS Code, Codex, or another MCP app**                    | [Other AI Apps](#other-ai-apps)                               |

---

## Connect the Marketplace

### Claude Desktop (Guided Setup)

New to plugins? It takes about five minutes and needs no programming.

- A **marketplace** is a catalog of plugins that Claude knows where to find. This repository is the Uphold marketplace
  (`uphold`).
- A **plugin** adds new tools and instructions to Claude.

#### Add the marketplace and install a tool

1. Check that Node.js 24 or newer is installed: [How to check or install Node.js](#check-nodejs). The plugin starts a
   small program on your computer, and it will not start without it.
2. In the Claude desktop app, open **Customize > Plugins**.
3. If the **Uphold** marketplace is not listed, click **Add > Add marketplace > Add from a repository** and enter:

    ```text
    uphold/agentic-tools
    ```

4. In the **Discover** tab, pick a tool from [Available Tools](#available-tools) and install it.
5. Quit the Claude app completely and reopen it so the plugin starts.

Then [check that it works](#check-that-it-works).

> If no tools appear after reopening the app, add the server by hand instead: see
> [Claude desktop app, by hand](#claude-desktop-app-by-hand).

- **Update:** Update the plugin in **Customize > Plugins**, then quit and reopen the app.
- **Remove:** Uninstall the plugin in **Customize > Plugins**.

### Claude Code

```bash
# Add the marketplace once
claude plugin marketplace add uphold/agentic-tools

# Install a plugin from the catalog below (this example installs Uphold Enterprise API)
claude plugin install enterprise-api-mcp@uphold
```

Run `/reload-plugins` (or start a new Claude Code session) to load the plugin, then run `/mcp` to confirm the server is
connected. You can also run `/plugin` inside Claude Code to browse the `uphold` catalog interactively. Keep
auto-updates off and update on purpose: the server can read your client secret.

#### Manage plugins and marketplace

```bash
# Update the marketplace index and an installed plugin (then run /reload-plugins)
claude plugin marketplace update uphold
claude plugin update enterprise-api-mcp@uphold

# List what is installed
claude plugin marketplace list
claude plugin list

# Remove a plugin (and optionally the marketplace)
claude plugin uninstall enterprise-api-mcp@uphold
claude plugin marketplace remove uphold
```

### Other AI Apps

Apps such as **Cursor**, **VS Code**, and **Codex** do not use the Claude plugin marketplace.

These apps run a tool's MCP server straight from npm with `npx`. The steps below use **Uphold Enterprise API**; other
tools in [Available Tools](#available-tools) list their own package in their **Plugin README**.

#### Install the MCP server

1. Check that Node.js 24 or newer is installed: [How to check or install Node.js](#check-nodejs).
2. Find the newest version of the server. In a terminal:

    ```bash
    npm view @uphold/enterprise-api-mcp version
    ```

    It prints a number such as `1.0.0`. Use it wherever `<version>` appears below. Always write the exact number, never
    `latest`: the server can hold your sandbox secret, so you choose when it changes.

3. Add the server to your app's MCP settings:

    - **Cursor:** edit `~/.cursor/mcp.json`:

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

    - **VS Code:** edit `.vscode/mcp.json`, or run **MCP: Open User Configuration**. It uses `servers`, not `mcpServers`:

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

    - **Codex:** edit `~/.codex/config.toml`:

        ```toml
        [mcp_servers.uphold-enterprise-api-mcp]
        command = "npx"
        args = ["-y", "@uphold/enterprise-api-mcp@<version>"]
        ```

    - **Any other MCP app:** add a server that runs a command (often called a "stdio" server). The command is `npx` and
      the arguments are `-y` and `@uphold/enterprise-api-mcp@<version>`.

4. Restart the app, then [check that it works](#check-that-it-works).

- **Update:** run step 2 again, change `<version>` in your settings to the new number, and restart the app.
- **Remove:** delete the `uphold-enterprise-api-mcp` entry from your app's MCP settings and restart the app.

#### Agent skills (optional)

Skills teach your agent when and how to use a tool. They do not replace the MCP server.

```bash
npx skills add uphold/agentic-tools
```

To update skills later, run `npx skills update`. To remove them, run `npx skills remove`.

#### Claude desktop app, by hand

Only if the plugin install showed no tools. Add the same `mcpServers` entry as for Cursor to `claude_desktop_config.json`.
To open it, choose **Settings > Developer > Edit Config** from the Claude menu, as the
[Model Context Protocol guide](https://modelcontextprotocol.io/docs/develop/connect-local-servers) describes. The file is
at `~/Library/Application Support/Claude/claude_desktop_config.json` on macOS and
`%APPDATA%\Claude\claude_desktop_config.json` on Windows. If it already has an `mcpServers` section, add
`uphold-enterprise-api-mcp` inside it. Then quit the app completely and reopen it.

---

## Check that it works

Whichever way you installed, ask the agent:

> Search the Uphold Enterprise API documentation for how to create a user.

It answers from the documentation and shows the API calls. This needs no credentials, so it is a good first test.

To let the agent act in your Uphold sandbox (create test users, fund accounts and so on), also ask:

> Set up Uphold Enterprise API.

It walks you through adding your sandbox client ID and secret. You type the secret into a file on your computer, never
into the chat. That uses the `enterprise-api-mcp-setup` skill: if you installed the server with `npx` and skipped the
skills, follow [Set up credentials](./plugins/enterprise-api-mcp/README.md#set-up-credentials) in the plugin README
instead.

---

## Available Tools

| Tool                      | What it does                                                                                                          | Plugin ID                   | Requirements | Docs & Setup                                                                                                              |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------- | ------------ | ------------------------------------------------------------------------------------------------------------------------- |
| **Uphold Enterprise API** | Search Enterprise API docs (no credentials needed) and run sandbox actions (create users, KYC, fund accounts, trade). | `enterprise-api-mcp@uphold` | Node.js 24+  | [Plugin README](./plugins/enterprise-api-mcp/README.md) · [npm](https://www.npmjs.com/package/@uphold/enterprise-api-mcp) |

---

## Troubleshooting

- **The Uphold marketplace is not listed.** Re-add `uphold/agentic-tools` using the steps for
  [Claude Desktop](#claude-desktop-guided-setup) or [Claude Code](#claude-code). In Claude Code, run
  `claude plugin marketplace list` to verify.
- **No tools appear, or the server "failed to connect".** Usually Node.js is missing, older than 24, or not where the app
  looks for it. Check [Node.js](#check-nodejs). If `node --version` is fine in a terminal but the app still fails, see
  [Troubleshooting](./plugins/enterprise-api-mcp/README.md#troubleshooting) in the Uphold Enterprise API plugin README.
- **Error mentions `ETARGET` or "No matching version found".** First confirm the version is spelled exactly as
  `npm view @uphold/enterprise-api-mcp version` printed it. If it is, your machine's npm config is blocking very recent
  releases (`min-release-age` or `before`). Do not disable that setting: see
  [Troubleshooting](./plugins/enterprise-api-mcp/README.md#troubleshooting) in the Uphold Enterprise API plugin README,
  or ask your IT admin.

<a id="check-nodejs"></a>

<details>
<summary>How to check or install Node.js (for Node-based plugins)</summary>

1. Open a terminal:
    - **Mac:** **Terminal** (in Applications > Utilities)
    - **Windows:** **PowerShell**
2. Type `node --version` and press Enter.
3. If it prints `v24` or higher (for example, `v24.21.0`), you are ready.
4. If it prints a lower number or `command not found`, install the current LTS version from
   [nodejs.org](https://nodejs.org/), then close and reopen your terminal to check again.

</details>

---

## About this Repository

Each tool lives in its own folder under `plugins/`. Tool files are generated automatically by each tool's release
workflow (which opens a pull request here). Do not edit generated plugin files in this repository—make changes in the
tool's source repository instead.

## License

[MIT](./LICENSE)
