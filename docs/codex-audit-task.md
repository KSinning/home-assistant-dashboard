# Initial Codex audit

Start Codex in this repository and use the following task.

> Read AGENTS.md and perform a read-only technical audit of the repository and, if explicitly authorized and reachable, my live Home Assistant installation via MCP. First identify what tools and data are actually available. Verify the installed and latest stable versions against official documentation and release notes; do not assume live access or invent findings.
>
> Analyze architecture, YAML, automations, templates, scripts, JavaScript dashboards, integrations, energy and climate control, Zigbee/MQTT, reliability, security, and opportunities for newer native features. Inspect actual files, dependencies and existing tests. Check for conflicts, missing fallbacks, stale readings, restart recovery, manual overrides, secret handling and unnecessary complexity. Evaluate useful diagnostic scripts and offline tests.
>
> Deliver up to 15 evidence-based improvements with priority, impact, confidence, effort, risk, acceptance criteria, implementation dependencies and rollback. Write sanitized docs/system-audit.md and docs/optimization-roadmap.md on the development branch. Distinguish static analysis from live observations; keep private operational data out of this public repository.
>
> Do not change runtime configuration, deploy, invoke device actions, restart HA, install integrations, merge or modify the default branch. Present the implementation plan for approval first.

## Local MCP setup

For local Codex use, check the installed Codex version and official MCP configuration documentation:
https://developers.openai.com/codex/mcp/

A remote MCP server supporting bearer-token authentication may use a local Codex config entry similar to:

```toml
[mcp_servers.homeassistant]
url = "YOUR_APPROVED_MCP_ENDPOINT"
bearer_token_env_var = "HA_MCP_TOKEN"
```

This is a placeholder, not a verified connection. Use the actual server transport and authentication supported by your installation. Keep the token in the local environment or an approved secret store, never in Git. For private network endpoints, run Codex in an environment that can reach the authorized endpoint (e.g. the owner's local computer); do not expose Home Assistant publicly just to enable cloud access. Confirm that read tools are available before starting and restrict write tools where possible.

## Acceptance criteria

- Scope and evidence explicitly documented.
- No production changes or secret disclosures.
- Version-dependent recommendations have source links and dates, or are marked unverified.
- Recommendations are actionable, prioritized and testable.
- Static checks and any live read-only observations are accurately distinguished.
- Any inaccessible data, unavailable tools and unrun tests are listed.
