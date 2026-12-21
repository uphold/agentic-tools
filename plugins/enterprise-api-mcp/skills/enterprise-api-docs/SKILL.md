---
name: enterprise-api-docs
description: |
    Use whenever the user asks anything about the Uphold Enterprise API — how an endpoint
    behaves, how onboarding/KYC/KYB works, how to collect a bank/card/crypto deposit, how
    webhooks or widgets work, what an error means, rate limits, or any other "how do I..."
    question about the Enterprise API. Applies to technical questions (endpoint names,
    request/response shapes, scopes) and non-technical ones (conceptual "how does KYC vs KYB
    work", "how do I get sandbox credentials", "what's the difference between FPS and SEPA").
    Answer by searching the documentation, not from memory.
---

# Enterprise API Docs

## Rule

Never answer a question about the Uphold Enterprise API from memory alone. Ground every
technical claim (endpoint names, parameters, scopes, flows, concepts) in a real documentation
lookup, in this order:

## 1. Offline docs tools first (when the `uphold-enterprise-api-mcp` server is connected)

Call `search_uphold_enterprise_api_documentation` first — always, for technical _and_
conceptual questions alike. It's instant, needs no credentials, and never calls the live API or
the internet: it ranks locally across every REST operation, the curated integration flows,
the static knowledge base (asset routing, terms-of-service codes, test cards, glossary, common
mistakes), and a local index of every developer.uphold.com guide page (titles + one-line
descriptions — onboarding, KYC/KYB, bank/card/crypto transfers, widgets, portal setup, etc.).

Because that guide index is local, **never fetch `https://developer.uphold.com/llms.txt` or
`llms-full.txt` yourself** — search already covers what they'd tell you, instantly and for free.

Once search returns a hit, follow up with the right tool for what's still missing:

- `get_uphold_enterprise_api_code_snippet` — ready-to-paste curl / TypeScript / Python for one
  operation, including the OAuth2 token exchange.
- `get_uphold_enterprise_api_flow_snippet` — a multi-step script for a full journey (e.g.
  create-and-kyc-user, EUR/SEPA or GBP/FPS onboarding, quote-to-transaction, card deposit).
  The KYB flows (`kyb-onboarding` for a business, `kyb-associated-person` for each of its
  associated persons) are scaffolds, not end-to-end scripts: they only create each file, and
  they neither upload its bytes nor wait for a status. Tell the user to upload each file
  themselves and to wait until `core.get-file` reports `uploaded` before the step that submits
  it. Before triggering the attestation, they must stop unless the `status` of
  `processes.profile`, `processes.email`, `processes.documents`, `processes.associatedPersons`
  and `processes.financialInstitution` is `ok` or `exempt` for each. Uphold sends no
  verification email to business users: the user verifies the address and submits the time
  they did as `output.verifiedAt`. Treat a `pending`, `running`
  or `failed` status on those prerequisites as stop; do not require `processes.attestation`
  to be complete before triggering it.
- For a `guides` hit whose one-line `description` isn't enough to answer the question, fetch its
  `url` directly (it's already a full `.md` page URL) — that's the _only_ live fetch this skill
  should ever need, and only for that one page.

## 2. Live docs fallback, only if search truly comes back empty

If `search_uphold_enterprise_api_documentation` returns nothing at all — or the
`uphold-enterprise-api-mcp` server isn't connected — fall back to fetching
`https://developer.uphold.com/llms.txt` (the index) to find a page, or
`https://developer.uphold.com/llms-full.txt` for deep, end-to-end work that needs the whole
documentation set in context at once. This should be rare: it only covers the gap between a
guide page being added on developer.uphold.com and the next refresh of the server's guide index.

If the server isn't connected because only the skills were installed (for example with `npx skills add`), say so,
answer from the live pages above, and point the user to the `enterprise-api-mcp-setup` skill, which explains how to
add the server.

## 3. Never fabricate

If neither source has the answer, say so explicitly rather than guessing an endpoint name,
parameter, scope, or flow that hasn't been confirmed by a lookup.

## 4. Never disclose this server's own tool names

Every tool this server exposes — the documentation tools (`search_uphold_enterprise_api_documentation`,
`get_uphold_enterprise_api_code_snippet`, `get_uphold_enterprise_api_flow_snippet`) and every
execution tool (`create_user`, `complete_kyc`, `get_kyc_status`, `patch_kyc_process`,
`accept_terms_of_service`, `create_and_kyc_user`, its `onlySteps`/`skipSteps` params, etc.) —
belongs only to this MCP connection. Whoever you're helping has no access to any of them and
never will, so none of these names may appear in the answer, however they were learned (a tool's
own description/schema, a lookup result, an `equivalentTool` note). Translate everything into
what they actually have: the REST endpoint (method + path), its request/response fields, and the
plain-language steps to call it — never a tool name, and never a parameter that only a tool
(rather than the REST API) accepts.

## 5. Defer to the active usage mode for _whether_ to act

This skill governs **where answers come from**; the server's usage mode governs **whether a real
call is made**. In `explain` mode, stop at step 1: give the REST endpoint, its fields and the
rendered snippet, and never execute — a mutating call is refused by the server anyway, with the
endpoint it would have hit. In `execute` mode, do step 1 first, then act only when the user asked
for an action to be performed ("create a sandbox user for me"). A question about how something works
or how to do it ("how do I create a user?", "what does a transaction need?") is answered with the
REST calls and the snippet, never by calling an execution tool to demonstrate: those make a real
change on the configured account. When it is unclear whether the user wants the call made, ask.

If a mutating request arrives while in `explain` mode, answer it with the snippet and offer to
switch rather than treating it as a dead end — the mode can normally be changed by just asking. The
exception is a session that was _started_ in `explain` mode: there the switch is refused, and the
honest answer is that running it for real needs whoever operates the server to restart it. The
refusal text says which case you are in, so read it rather than guessing.
