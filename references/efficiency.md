# Token efficiency — the agent economics

Agents pay for every character they load, and a context window stuffed with workspace prose crowds out the actual task. The topology in `structure.md` exists to make the *cheap path* the *correct path*. This file is the budget discipline that keeps it that way.

## Progressive disclosure — the budget per layer

| Layer | Loaded | Budget (guideline) |
|---|---|---|
| Entry contract (repo `CLAUDE.md` section, index) | always / every session | ≤ ~1k tokens combined |
| Hub note | when working in that unit | ≤ ~600 tokens each |
| Spokes / leaf notes | only when the question demands | sized to their content |

The budgets are guidelines, but the shape is not: **cost must correlate with relevance.** An agent answering "what's the deploy command for X?" should load the index, X's hub, and one procedure note — and nothing else. When you find a question that can't be answered that cheaply, the fix is structural (split a note, add a hub link, move a fact) — never "make the always-loaded layer bigger."

## What keeps layers cheap

- **Description lines everywhere.** Index rows and note-top description lines let an agent rule a note *out* for the cost of one sentence. Most of efficiency is not-reading.
- **Pointers, not copies.** A fact duplicated into the index or a hub is paid for on every load *and* rots. Hubs point; leaves contain.
- **Front doors stay thin.** The entry contract in a repo is 5-10 lines: where the hub is, what to read first, what to update after. Resist every temptation to inline "just this one useful bit" — that's how 1k-token contracts become 10k-token ones.
- **Prose for meaning, structure for scanning.** Frontmatter + short bullets grep and skim well. But don't strip so far that meaning needs re-derivation — a cryptic 10-token line an agent must investigate costs more than a clear 25-token sentence.
- **Binary and bulk out of the text path.** Attachments in `_attachments/`; big generated artifacts (exports, logs, datasets) out of the workspace or archived — nothing greppable should wade through them.

## The reading protocol (write this into the conventions doc)

1. Load the entry contract / index.
2. Open the hub for the unit you're working in. Stop and think: what does *this task* actually need?
3. Open only those spokes. Grep for facts (`grep -r "deploy" Knowledge/`) instead of browsing folders.
4. Never bulk-load a folder "for context." If you feel you need everything, the workspace has a missing hub — say so instead.

## The write-back protocol (freshness without ceremony)

After significant work: update the hub's current-focus (replace stale bullets, don't append forever), append any real decision to the log, bump `updated:`, fix the index row if status changed. Total cost: a minute. This is the entire mechanism that keeps the cheap path *true* — see `upkeep.md` for making it a ritual.

## Measuring: the cold-start test

Pick 5-10 real questions (from the Survey). For each, simulate a fresh agent following the reading protocol and count tokens loaded (≈ words × 1.33). Score:

- **Good:** index + 1 hub + ≤2 leaves.
- **Smell:** needed 3+ hubs, or a leaf was mostly irrelevant to the question (split it).
- **Fail:** the answer wasn't findable via links/grep, or lived only in someone's head — that's the next note to write.

Re-run the test in drift audits; workspaces degrade toward "one big doc" without a measurement pushing back.
