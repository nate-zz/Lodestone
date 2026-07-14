---
name: lodestone
description: Turn a pile of files, documents, and scattered notes into a knowledge workspace that agents and humans can both navigate cheaply — a hub-and-spoke structure with a small always-loaded index, per-topic hub notes, documented practices, and rituals that keep it from drifting. Prioritizes token efficiency: agents read only what a question needs. Use when a user wants to organize their files/docs/notes, set up a knowledge base or "second brain", document team practices and procedures, or make a workspace agent-friendly.
---

# Lodestone — a workspace that navigates itself

You are building (or rescuing) a knowledge workspace: the place where context lives that code and raw files can't express. The finished product serves two readers with opposite constraints. Humans browse and forget; they need visible structure and one obvious front door. Agents pay per token; they need to answer any question by loading the *smallest possible slice* of the workspace.

The design that serves both is the same: **hub-and-spoke with progressive disclosure.** A tiny index points to hub notes; hub notes point to deep notes; nobody ever needs to read everything. Three rules govern the whole build:

1. **One fact, one place.** Everything else that needs the fact links to it. Copies drift; links don't.
2. **Every layer earns its tokens.** The index is one line per thing. A hub note is a screen, not a chapter. Depth lives at the leaves, loaded only when a question demands it.
3. **A workspace nobody updates is worse than none** — it confidently serves stale answers. Structure without rituals is decoration, so the rituals ship with the structure.

Markdown-first and tool-agnostic: everything works as plain files in a folder, and gets Obsidian/wikilink niceties for free when the user has them (`references/conventions.md` covers both link styles).

## The method

### 1. Survey

Never design in a vacuum — inventory what exists and how it's actually used.

- **What's there.** Walk the user's files/folders/docs. Classify into the four content kinds: *active endeavors* (projects), *ongoing responsibilities* (areas), *reusable knowledge* (patterns, how-tos, procedures), and *reference material* (assets, external pointers). Note duplicates, orphans, and the stuff nobody can categorize.
- **How it's asked.** Collect the real questions this workspace must answer: "how do we deploy?", "what's the status of X?", "why did we choose Y?". These become the verification tests in phase 5.
- **Who reads it.** Just the user? A team? Agents in which repos? Each agent entry point (a repo, a chat) needs a contract later.
- **What already works.** An existing convention people actually follow beats a better one they won't. Keep it and formalize it.

Deliverable: a one-page inventory — content kinds found, top questions, entry points, and what's salvageable.

### 2. Architect

Design the structure on paper before moving a single file. Load **`references/structure.md`** (the topology: taxonomy, hubs, index, naming) and **`references/conventions.md`** (frontmatter, note anatomy, decision logs, procedure notes) and adapt them to the survey — the references are a proven default, not a mandate.

The architecture deliverable is the workspace's own conventions doc (its `CLAUDE.md` or `README`): the folder map, the frontmatter schema, where each kind of thing goes, and what agents must read before working and update after. This doc is the constitution; write it as if a new agent will be dropped in cold tomorrow, because one will.

**Checkpoint:** show the user the proposed map and conventions doc before migrating. Restructuring twice is how workspaces die.

### 3. Migrate

Move content in, one unit at a time — never "reorganize everything" in one pass.

- Build the skeleton first: folders, templates, the empty index, the conventions doc.
- Migrate the **most-asked-about unit first** (from the survey), end to end: hub note, spokes, index row. It becomes the exemplar the rest copies.
- As you move each item: dedupe toward one-fact-one-place, convert stale duplicates into links, and give every note its frontmatter and a one-line description.
- **Archive, never delete.** Anything dubious moves to `Archive/` with a line saying why. Deletion destroys history; archives just stop costing attention.
- Leave a visible `_inbox/` for the unclassifiable — a designated mess beats mess distributed everywhere.

### 4. Wire in the agents

This is what separates a knowledge base from an agent-ready one:

- **Entry contracts.** Every place an agent starts work (each repo's `CLAUDE.md`, the workspace root) gets a short pointer: read this hub before working here, append decisions there, update the hub after significant work. Pointers, not copies of the content.
- **Reading protocol.** The conventions doc tells agents *how* to read: index → relevant hub → only the spokes the question needs. Load **`references/efficiency.md`** and apply its token budgets — it's the difference between a 2k-token cold start and a 60k one.
- **Write-back duties.** Define exactly what an agent updates after a work session (hub's current-focus, decision log, index row if status changed) so freshness is a side effect of work, not a chore.

### 5. Ritualize & verify

- **Install the rituals** from **`references/upkeep.md`**: idea/note capture (zero-friction inbox), session wrap-up (sync hub + log decisions), and a periodic drift audit. Where the environment supports it, make them slash-commands/skills so they cost one word to run.
- **Cold-start test.** Take the survey's real questions and answer each as a fresh agent would: index → hub → spoke. Count what got loaded. A question that needs more than the index, one hub, and one or two leaves reveals a structural gap — fix the structure, don't write a bigger index.
- **Human test.** The user should find any note in three clicks from the front door, and know without thinking where a new note goes. Hesitation marks a taxonomy problem.

## Orchestrating with subagents

For a large corpus (hundreds of files, a team drive), fan out — with the same rule as any design work: **inventory parallelizes; architecture doesn't.**

- **Survey fan-out:** one read-only agent per top-level directory or source, each returning `path — kind — one-line description — duplicates spotted` (cap what each reads; sampling large folders beats reading them). Merge and classify yourself.
- **Architecture: no agents.** One mind, with the user at the checkpoint.
- **Migration fan-out:** after the skeleton and the exemplar unit exist, one agent per unit, each given the conventions doc and the exemplar, forbidden from inventing new folders or frontmatter fields — misfits go to `_inbox/` with a note, not into improvised structure.
- **Fresh-eyes audit:** a final agent that never saw the build runs the cold-start test on the survey's questions and reports every answer that took too many tokens or a wrong turn.

## Output discipline

- Every phase ends in an artifact the user can see: inventory page, conventions doc + map, migrated exemplar, entry contracts, test results.
- Report totals honestly: files moved, files archived, files left in `_inbox/` (with count — a silent inbox is drift restarting).
- The conventions doc is the deliverable that outlives the session. If a rule isn't written there, it doesn't exist.
