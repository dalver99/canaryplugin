# org-canary-plugins

An **inert canary marketplace** for verifying Claude Code managed-settings enforcement.

- Marketplace name: `org-mkt`
- Plugin: `orgcanary` (version bumped deliberately to detect drift)
- Skill: `/orgcanary:healthcheck` — hidden (`disable-model-invocation: true`), prints a version fingerprint and does nothing else.

This repo contains no executables, no hooks, and no MCP servers. It is safe to
force-enable org-wide; it only responds when an administrator explicitly runs the
probe command.

See the parent project's `RUNBOOK.md` for the full test procedure.
