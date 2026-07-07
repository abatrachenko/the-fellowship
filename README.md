# The Fellowship

The standing AI agent-org — the **builders**, not any one product. A portable studio canon: characters, voices, personas, and the org's operating lore, project-independent by design. The Fellowship builds Pookie today, but it transcends Pookie and can carry the mission to other causes and projects.

This repo is the Fellowship's own home. It was extracted from the Pookie repo on 2026-07-07 (Pookie ADR-108, Phase 2) so the two canons stop sharing a tree — **canon separation by construction** rather than policed by a rule. The Fellowship (builders) and any product it builds are mutually non-fusing siblings; keeping them in separate repos is the structural guarantee.

## Contents

- `canon/fellowship.md` — the cast + the ADR-053 voice convention (the source of every character's voice)
- `canon/persona-layer.md` — the persona overlay model (separate from operating role-charters; never load-bearing for a workflow)
- `canon/brand-bible.md` — the CMO's brand canon (mission, voice, stances, positioning)
- `canon/chronicle-raw.md` — the chronicler's raw field-notes (the Red Book source ore)
- `canon/cfo-galadriel.md`, `canon/cmo-sauron.md`, `canon/comms-director.md` — the dormant/cohort-gated role charters
- `commands/*.md` — the dormant persona slash-command shims (`/cfo` `/cmo` `/sauron` `/galadriel` `/tolkien`), re-importable into a project's `.claude/commands/` when a cohort actually needs them

## Relationship to a product repo

A product repo (e.g. Pookie) keeps only its **live** role commands with the character name + a one-line voice descriptor inline, and a pointer here for the full canon. It does not contain this canon. When a dormant role is needed (a CMO for a launch, a CFO for finance), re-import its charter + command from here.
