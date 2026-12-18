# AGENTS.md

Guidance for AI agents and humans working in this repository.

## What this repository is

The public hub for the Uphold agentic tools: a Claude Code marketplace (`uphold`) with one folder per tool under
`plugins/`. The only tool so far is `enterprise-api-mcp`, in `plugins/enterprise-api-mcp/` (`source:
"./plugins/enterprise-api-mcp"`). No server bundle is stored here: the plugin starts the server from npm with
`npx -y @uphold/enterprise-api-mcp@<version>`. The root `README.md` is the hub's own: Configuration and a Catalog.

## Generated files: do not hand-edit

These come from the release of `@uphold/enterprise-api-mcp` and are overwritten by the next one:

- `plugins/enterprise-api-mcp/skills/`, replaced as a whole.
- `plugins/enterprise-api-mcp/.claude-plugin/plugin.json`, the plugin manifest, which pins the server version.
- `plugins/enterprise-api-mcp/README.md`, the plugin README of the release.
- This plugin's entry in `.claude-plugin/marketplace.json`.

A fix to any of them belongs in the source of the server, then a new release.

Maintained here by hand: the root `README.md`, `LICENSE`, `AGENTS.md`, `CLAUDE.md`, `.github/`, and the top-level fields of
`.claude-plugin/marketplace.json` (`name`, `owner`).

## How a release arrives

After the server is published to npm, its release opens one pull request here from a `deploy/enterprise-api-mcp-<version>`
branch, titled `Update enterprise-api-mcp@<version>`. Review it, check that validation passes, and merge it. Nothing else
deploys: merging makes the new version available to marketplace users.

## Validate

```bash
claude plugin validate .
claude plugin validate plugins/enterprise-api-mcp
```

Run them from the root of the repository: the first checks the marketplace, the second the plugin. The release runs both
before opening its pull request.
