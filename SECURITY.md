# Security Policy

## Reporting a Vulnerability

If you find a security vulnerability in this repository, report it responsibly.

**Do not open a public issue for a vulnerability.** Report it by email to security@uphold.com.

## Scope

This repository is a Claude Code marketplace. It holds marketplace metadata, a plugin manifest and skill definitions
(structured prompts). It stores no server code: the plugin starts the server from npm with
`npx -y @uphold/enterprise-api-mcp@<pinned version>`. The server handles authentication and authorization itself.

- Credentials live in the user's own configuration file (`~/.config/uphold-enterprise-api-mcp/config.json`), never in
  this repository.
- No skill asks a user to paste a credential into the chat.

Concerns most relevant to this project:

- A plugin manifest that launches an unpinned or unexpected package version.
- Configuration templates or documentation with hardcoded or leaked credentials.
- Prompt injection paths in skill workflows.
- Skill text that could lead to unintended data exposure.

Problems in the server itself belong to the `@uphold/enterprise-api-mcp` package; report them the same way.
