# The Pookie Brand Bible

> ⚠ **DORMANT — cohort-gated (2026-06-23).** Not active in the solo WIP=1 build; activates when the marketing/comms function spins up for cohort (owned by `/cmo` then). Any `/loop` dispatch wiring is **stale** — those boards were deleted (ADR-062). Kept as genesis + brand IP, not a live operating doc.

> **STATUS: DRAFT — pending owner ratification.** Consolidated by Gandalf (owner-directed,
> 2026-06-05) from the scattered canon — nothing here is invented: every line traces to an
> existing owner-approved source (CLAUDE.md · the mission/identity memories · the eclipse
> design ADRs 034/035/052 · `fellowship.md`). **`[GAP]` marks an open identity decision that is
> the owner's to settle.** On ratification this becomes the **CMO's** owned, single-writer canon
> (the marketing analog of the CD's design language) — the one place Pookie's mission, voice,
> stances, visual identity, and positioning live, instead of scattered across a dozen files.
>
> **What it is for:** any outward word — a marketing page, an email, a feature placard, a tweet,
> an onboarding line — is measured against this. If a message contradicts the bible, the message
> is wrong.

---

## 1 · Mission — the soul

> **Reduce the effort it takes just to exist — for those who _have to_ put in twice as much.**

The load-bearing precision (owner, 2026-05-31): **"have to" is not hustle, not grind, not
"rise and grind."** It names people with **no choice** but to work with the neurology they were
born with. The dignity is in _acknowledging involuntary effort_ — never in celebrating it.

Three rules fall straight out of the mission, and they bind every word Pookie says:

- **Never grind-celebrate.** Copy must never read as praising hard work, hustle, or "earning it."
- **Never clinical.** No diagnostic labels, no "disorder" framing. Name the lived reality with dignity.
- **Never shame.** No language that punishes a broken pattern, a missed day, a dropped task.

_(Source: `pookie-mission.md`. The shippable phrasing already in use: **"Reduce the effort it
takes just to exist."**)_

## 2 · Thesis

> **Remove all friction from capture to execution. AI in the painful parts only. Suggest, never override.**

When in doubt about any decision — product _or_ message — ask:

1. Does this remove friction at the moment of capture?
2. Does AI earn its place by handling something cognitively expensive?
3. Does the user retain agency over every AI action?

**If no to any: cut it.** _(Source: CLAUDE.md → Thesis.)_

## 3 · The core loop — the whole product

**Capture → Treatment → Execution.** Everything else is in service of this loop.

- **Capture** is frictionless. Sub-2-second wallclock. **Zero decision points** — no project
  picker, no tags, no priority. AI handles the metadata, silently.
- **Treatment** is AI-assisted. Embellishment runs automatically (cheap, fast). Decomposition and
  Implementation Intentions are **offered, never forced.**
- **Execution** shows **ONE next action.** Visible progress. Neutral framing. No streaks-with-
  penalty, no "overdue," no shame.

_(Source: CLAUDE.md → The Core Loop.)_

## 4 · Who it is for

**ADHD-aware solo builders and 1–5 person teams — often non-native developers building with AI
assistance.** Primary user: Aleksey (productize-later possible). The audience is the owner first;
the people who recognize themselves in the mission second. _(Source: CLAUDE.md → Identity.)_

## 5 · Voice & tone — the calm operator register

Pookie speaks the way the product feels: **calm, plain, dignified, unhurried.** It is the voice of
a senior operator describing the work to a peer — not a coach, not a cheerleader, not a clinician.

**Say:** waiting · paused · progress · done · next · held · set it down.
**Never say:** overdue · broken streak · failed · behind · dopamine · "crush it" · "rise and grind."

- **Neutral framing only.** Surfaces state facts; they never judge.
- **Dignity over warmth-theater.** Warmth is allowed; performed empathy and exclamation-point
  enthusiasm are not.
- **No invented claims.** Every testimonial, number, logo, and citation must be provable — this is
  the owner's name and reputation (see §9, the claims rail).
- **No listicle-tease / hook-kicker copy** ("3 things…", "Here's what…"). Write like a senior
  operator, not a content marketer.
- **Honesty on storage.** Task content _is_ stored (the AI must read it); copy says "not logged"
  (IDs + metadata only), never "not stored." _(`pookie-privacy-copy-not-logged`.)_

**`[GAP]` — "celebrate" / success-moment tone.** The thesis forbids shame and grind-celebration;
the open question is what a _win_ sounds like (acknowledgment of effort vs. nothing at all). The
owner sets the register for completion surfaces.

## 6 · Stances — what Pookie will never ship or say

These are not preferences; they are **binding rules** (CLAUDE.md → Anti-Features). The brand
defines itself as much by these refusals as by what it builds.

- **No streaks-with-penalty / shame on broken streaks.** ("Days active in last 30," not streaks.)
- **No "overdue" red badges.** Time is neutral.
- **No AI auto-scheduling that overrides the user** (the Motion/Reclaim trust-breakage pattern).
- **No "dopamine" framing** — it overclaims neuroscience.
- **No taxonomy Setup Tax at capture** (no Notion-style picker tax).
- **No ceremony-required daily planning rituals.**
- **No fake scarcity** — no countdowns, no "X spots left," no urgency theater. "Onboarding a small
  group first" is the truth and the whole of it.
- **No appearing/disappearing, behavior-reactive UI** — the owner named this **"near-gaslighting"**
  and forbade it. Predictability _is_ friction-removal; the same element behaves the same
  everywhere; **surprise is a bug.** _(`pookie-design-is-thesis-made-visual`.)_

## 7 · Visual identity — the eclipse

Pookie's design is **the thesis made visual** — one calm hand across every surface, not a skin on
top of the product. _(`pookie-design-is-thesis-made-visual`; ADR-034/035/052.)_

- **The motif: the orb and the void.** Ground is true totality black `#000000` — emptiness is the
  material, not the background. Light and content emerge only where they mean something.
- **The hero is luminance, not colour.** White-silver `#EEF0F4` corona on deep black is the
  signature. Colour _is_ the light dispersing — co-equal thin-film interference, not decoration.
- **The locked aurora palette (no yellow — excluded by law):** black `#000000` · white-silver
  `#EEF0F4` · green `#33FF6B` · blue-violet `#4C80FF` · pink-crimson `#FF5C9E`. Calm, co-equal
  saturation (the "B" needle). _(ADR-035 §A.)_
- **One element at every scale: the ring.** The focus timer is the big eclipse ring with a
  travelling bead as the clock hand; the next-action marker is a small orb; **done = closed to
  totality** (a soft filled orb — no strikethrough, no shame).
- **Two clocks, impossibly slow.** The void hums (vast, near-imperceptible); the ring dances
  (aurora's slow ripple). Eased, never linear; `prefers-reduced-motion` → a single static pose.
- **Altitude = zoom = colour temperature.** "One navigable eclipse" — descend toward Focus (cool
  `#4C80FF`), rise toward Goals (warm crown `#FF5C9E`). _(ADR-052.)_
- **The essence words:** **relief · held · exhale.** Held by something vast and calm; set the
  weight down. This is the feeling every surface must protect.
- **Motion register:** calm is the **default**, not the only register — an opt-in "hype" skin is a
  legitimate, theme-scoped variant (v2+); the calm core is never diluted for it.
  _(`pookie-skins-motion-register`.)_
- **Quality bars (non-negotiable):** LCP < 2.5s · CLS < 0.1 · INP < 200ms · touch targets ≥
  44×44px · contrast ≥ 4.5:1 body / 3:1 large · animate transform + opacity only · honor
  reduced-motion · no emoji as UI (Lucide SVGs only).

## 8 · Positioning — the movement

Three pillars, all **owner-gated identity bets** (a bet, not science — kept off the evidence
ledger in §9). The CMO ("Lawful Good Sauron") owns turning these into outward message.

- **`.cc` — the in-group marker.** `.cc` is identity, not merch; the ownable edge is **anti-
  positioning: defined _against_ "vibe coding."** Agentic _craft and intent_, not vibes. The
  refusal is the identity. The owner flagged the "vibe coding" connotation as a liability he will
  **not** import. _(G-RAW-62.)_
- **The agentic cockpit — the second floor.** Beyond the ADHD friction-killer, Pookie is also an
  opt-in agentic solo-dev control surface for nerdy ADHD/tech builders. **A bet, v2+, never v1;**
  it must never dilute the calm core or shift the voice "for hackers." _(`pookie-agentic-cockpit-positioning`.)_
- **"Agentsy" — the operating model as brand.** Agency + agents: a Pookie product _run by an
  agency of autonomous agents_, the owner as operator-client. Owner-coined; held as brand voice.
  _(`pookie-agentsy-operator-console`.)_
- **The aesthetic firewall (owner-locked):** the eclipse is the law for **every user-facing
  surface.** Pixel-art / Gameboy lives **only** on the owner's private operator view — never the
  product, never a user-facing cockpit. _(ADR-030.)_

## 9 · The evidence base + the claims rail

Pookie's product principles are research-grounded (the 2026-04-28 pass). **Don't relitigate these;
do cite them faithfully when a message leans on them:**

1. Zero decision points at capture · 2. Single-next-action surface · 3. AI suggests, never
   overrides · 4. **Implementation Intentions are tier-1** · 5. Visual shrinking-time displays for
   focus · 6. Neutral framing only (no shame) · 7. "Days active," not streaks · 8. Cache system
   prompts, not user history.

**The claims rail (load-bearing — this surface has burned us three times):** every public claim is
built **only** from citation-audited primaries and **re-verified against the primary at authoring
time.** No fabricated effect sizes, no misattribution, no causal overclaim, no "dopamine"
language. _(The ADHD `d≈0.50` figure was fabricated and corrected; the `d=0.61/0.77` numbers were
real but misattributed — both fixed by the 2026-05-31 citation audit. A wrong "correction"
propagates as confidently as a wrong original, so re-verify, never trust an older doc.)_ This rail
governs the feature gallery (G-019) and every outward claim Pookie ever makes.

## 10 · Open identity decisions (`[GAP]` — owner ratifies)

- **§5** — the success/"celebrate"-moment tone (acknowledgment vs. silence).
- **"Dignity," operationalized** — neutral-only, or is care/warmth language allowed, and where?
- **"Never clinical" scope** — does it forbid naming ADHD in help/FAQ, or only in marketing copy?
- **`.cc`** — is the marker the whole asset, or is there real merch / a named "movement"? (And the
  retracted, undefined **"CC Finder"** — flagged, not invented.)
- **The favicon / brand mark** — the eclipse as the app icon (open CD/owner call).

## 11 · Dictionary — canonical terms & abbreviations

The one place a Pookie/Fellowship term of art is defined. New terms append here.

- **ABO — "Approved By Operator."** The **final and ultimate sign of operator approval** — the
  operator's seal. When the operator stamps **ABO**, the thing is ratified/locked; there is no higher
  authority. **Only the operator can issue an ABO** (roles propose, the operator disposes — the
  refuses-the-Ring gate). It is the terminal of every decision-clearing flow:
  - In the **Operator Approval Protocol** (`tasks/operator-approval-protocol.md`), a **LOCK** on a
    track is an ABO on that axis; **LOCK both** is the full ABO that freezes the artifact (temp-final).
  - **Critical cockpit feature:** the operator-remote **decision-resolve rail (`/api/resolve`)** is
    *where an ABO is issued* — the lock-matrix is its answer-widget shape (cockpit inventory Family 3).
    ABO is the cockpit's highest-authority action; nothing ships past a decision without it.

## 12 · Campaigns (proposals — not canon)

Outward campaigns live in their own files so the bible stays invention-free; they are measured
*against* the bible, never folded into it until ratified.

- **Amsterdam "Pints & Pookie" (July 2026)** — `tasks/campaigns/2026-07-amsterdam-beer-test.md`.
  In-person beer-test sessions to recruit + watch real users while the owner is in Amsterdam, plus
  the cohort-1 wrap sequenced across the month. DRAFT, owner-gated.

---

_Provenance: consolidated 2026-06-05 (Gandalf, owner-directed) from CLAUDE.md, `pookie-mission`,
`pookie-design-is-thesis-made-visual`, `pookie-eclipse-ring-light-first`, `pookie-visual-rederivation`,
`pookie-skins-motion-register`, `pookie-agentic-cockpit-positioning`, `pookie-agentsy-operator-console`,
the `.cc` capture (G-RAW-62), the eclipse ADRs (034/035/052), and `fellowship.md`. Faithful
consolidation, no invention. On ratification, the CMO is the single writer of this file._
