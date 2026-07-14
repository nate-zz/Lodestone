# Structure — the topology

The proven default shape. Adapt names to the user's vocabulary; keep the topology.

## Hub-and-spoke, three layers

```
Home.md                      layer 0: the index — one line per thing, always loaded
├─ Projects/<Name>/<Name>.md      layer 1: hub notes — one screen of current truth
│  ├─ <Name> Decisions.md         layer 2: spokes — depth, loaded on demand
│  ├─ <Name> Ideas.md
│  └─ <topic notes>.md
├─ Areas/…                        (same pattern per area)
└─ Knowledge/…                    (leaf notes, indexed by topic)
```

- **Layer 0 — the index.** One line per project/area/topic: link, status, one-sentence description. Hard cap: it must stay readable in one screen and cheap in one context load (≤ ~100 lines). When it outgrows that, split by section, don't grow the lines.
- **Layer 1 — hub notes.** One per unit. Current focus, status, how to run/do the thing, links to every spoke. A hub answers "where do I look?" for its whole unit; it is a table of contents with a pulse, not an essay. Target: fits on a screen.
- **Layer 2 — spokes.** Decision logs, meeting notes, deep dives, procedures. Unbounded depth is fine here — nothing loads a spoke without deciding to.

## Taxonomy (PARA-shaped)

| Folder | Holds | Test |
|---|---|---|
| `Projects/` | Active endeavors with an end state | "Will this be *done* someday?" |
| `Areas/` | Ongoing responsibilities | "Is this maintained forever?" (finances, design taste, ops) |
| `Knowledge/` | Reusable patterns, how-tos, procedures | "Would a future project want this?" |
| `Ideas/` (or `_inbox/`) | Captured, not yet processed | zero-friction capture target |
| `Templates/` | Note skeletons | one per note type |
| `Archive/` | Retired anything | moved, never deleted, with a why-line |
| `_attachments/` | Binary files | keeps folders greppable |

Rules of thumb: folder names plural and shallow (two levels is almost always enough — depth taxes both clicks and path tokens); a project folder's name matches its hub note's name matches its `project:` frontmatter value, exactly.

## Where code meets knowledge

When repos exist, keep a hard separation: **code and its mechanics live in the repo; context the code can't express lives in the workspace** (why-decisions, status, cross-project patterns, procedures). The two link to each other:

- Repo → workspace: the repo's `CLAUDE.md`/`README` points at the hub note ("read before working here").
- Workspace → repo: the hub's frontmatter carries `repo:` with the absolute path.

Never duplicate repo facts (commands, file layout) into the workspace — they rot instantly. Point instead.

## Naming

- Filenames say what the note is, in the reader's words: `Postgres and Migrations.md`, not `notes-2024-03-v2.md`.
- Names are stable identifiers — links depend on them. Rename only with a link-sweep.
- Prefixes that sort well beat clever names: decision logs as `<Name> Decisions.md`, one convention everywhere.

## One fact, one place

The load-bearing rule. A deploy procedure lives in *one* note; every project that deploys links to it. When you find the same fact in two places during migration: pick the canonical home (usually `Knowledge/` if reusable, the hub if project-specific), reduce the other to a link. A fact that appears twice is already two versions — you just haven't diverged yet.
