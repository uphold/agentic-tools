# AGENTS.md

Guidance for AI agents and humans working in this repository.

## What this repository is

The public hub for the Uphold agentic tools: a Claude Code marketplace (`uphold`) whose only plugin so far is
`enterprise-api-mcp`. The root of this repository is the plugin (`source: "./"`), so `skills/` also serves
`npx skills add uphold/agentic-tools`. No server bundle is stored here: the plugin starts the server from npm with
`npx -y @uphold/enterprise-api-mcp@<version>`.

## Generated files: do not hand-edit

These come from the release of `@uphold/enterprise-api-mcp` and are overwritten by the next one:

- `skills/`, replaced as a whole.
- `.claude-plugin/plugin.json`, the plugin manifest, which pins the server version.
- `README.md`, replaced by the plugin README of the release.
- This plugin's entry in `.claude-plugin/marketplace.json`.

A fix to any of them belongs in the source of the server, then a new release.

Maintained here by hand: `LICENSE`, `AGENTS.md`, `CLAUDE.md`, `.github/`, and the top-level fields of
`.claude-plugin/marketplace.json` (`name`, `owner`).

## How a release arrives

After the server is published to npm, its release opens one pull request here from a `deploy/enterprise-api-mcp-<version>`
branch, titled `Update enterprise-api-mcp@<version>`. Review it, check that validation passes, and merge it. Nothing else
deploys: merging makes the new version available to marketplace users.

## Validate

```bash
claude plugin validate .
```

Run it from the root of the repository. The release runs it before opening its pull request.
