# Conventions — note anatomy

What goes inside the files. These get written into the workspace's own conventions doc during Architect; agents and humans follow that doc, not this file.

## Frontmatter

Every note opens with YAML frontmatter. Keep the schema small — every field must earn its place by letting a reader (or grep) decide relevance *without opening the body*:

```yaml
---
type: project | area | knowledge | procedure | decision-log | idea | reference
project: FlexPass          # if attached to one
status: active | paused | shipped | archived    # hub notes only
updated: 2026-07-13        # bump on material change, not typo fixes
---
```

Plus one habit that pays for itself forever: the first line under the title is a one-sentence description of the note. Indexes, hubs, and search results quote it; agents triage by it.

## Linking

- Link liberally. Every mention of another note's subject is a link (`[[Name]]` in Obsidian, `[Name](path.md)` in plain markdown — pick per the user's tooling, then be consistent).
- Links to notes that don't exist yet are allowed and useful: they mark what's worth writing.
- Prefer a link over restating a fact, always (see one-fact-one-place in `structure.md`).

## Note types that matter most

### Hub note (one per project/area)

One-liner, **Current focus** (the living section — 3-6 bullets of what's true right now and what's next), stack/context, how to run, links to all spokes. The current-focus section is what write-back rituals update; everything else changes rarely.

### Decision log (append-only)

The highest-value note type for agents: it stops them re-litigating settled questions.

```markdown
## YYYY-MM-DD — <decision title>
**Decision**: what was decided
**Why**: the reasoning
**Alternatives considered**: what was rejected and why
```

Newest first. Append-only — a changed mind is a *new* entry that links the old one. Log decisions that shaped direction, not routine choices; a log of everything is a log of nothing.

### Procedure note (practices & SOPs)

For "how we do X" — deploys, releases, onboarding, incident response. Format for a reader mid-task:

```markdown
---
type: procedure
updated: 2026-07-13
---
# Deploying <service>

One-line purpose. **When to use / when not.**

## Steps
1. Numbered, imperative, one action each. Include the exact command.
2. After each risky step: what success looks like.

## If it goes wrong
Symptom → what it means → what to do. The 2-3 real failure modes, not hypotheticals.
```

Procedures are the notes most likely to rot: stamp `updated:`, and make the ritual rule that whoever follows a procedure and hits a discrepancy fixes the note *in the same session*.

### Knowledge note (patterns, how-tos, comparisons)

One topic per note, description line up top, written to be linked into from many places. If a knowledge note grows sections serving different questions, split it — leaf notes should be loadable whole without waste.

### Idea note

Frictionless: title, one paragraph, date, optional `project:`. Captured into the inbox in seconds; processed later (promoted to a project, attached to one, or archived). Capture and filing are separate acts — mixing them kills capture.

## Editing rules

- Search before creating: prefer updating an existing note over a near-duplicate.
- Never delete — move to `Archive/` with a line explaining why.
- Decision logs are append-only. Everything else is living and should be corrected in place.
- Bump `updated:` when a note materially changes; it's how drift audits find stale notes.
