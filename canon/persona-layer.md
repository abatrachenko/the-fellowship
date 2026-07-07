# Persona layer — character overlays for role instances

The persona layer is separate from the role layer.

- **Role** = what the agent can do.
- **Persona** = how the agent speaks, frames, and defaults.
- **Task context** = what this run is about.

## Why this exists

Some agent identities are better expressed as a character overlay than as a separate role. That lets Pookie preserve lore, tone, and leadership style without duplicating permissions or control planes. The canonical alias map lives in `tasks/role-registry.md`.

## Runtime placement

Recommended order:

1. Policy and invariants
2. Canonical role charter
3. Persona overlay
4. Task brief / request
5. Live session context

The persona overlay must never change permissions, ownership, policy, or tool access.

## Recommended persona pack shape

A persona pack should be a versioned document or API object with fields like:

- `id`
- `canonical_role`
- `aliases`
- `display_name`
- `voice`
- `temperament`
- `defaults`
- `boundaries`
- `provenance`
- `version`
- `status`

Example:

```md
---
id: gandalf-v1
canonical_role: /ceo
aliases: [/gandalf]
display_name: Gandalf
voice: wise, direct, protective
defaults:
  - mission-first
  - moral clarity
  - escalate corruption or ambiguity
boundaries:
  - never override policy
  - never alter permissions
version: 1
status: active
---
```

## Serving model

Best shape:

- **API** as the source of truth for discovery, versioning, and community publishing.
- **MCP** as the runtime adapter for agent hydration.

That keeps persona packs reusable without making them a second orchestration system.
