# Upkeep — rituals and rescue

Structure decays by default: focus sections go stale, new files land wherever, duplicates creep back. Upkeep is designed as *rituals* — small, named, repeatable acts cheap enough to actually happen. Where the environment supports it (Claude Code skills, slash commands, scripts), implement each ritual as a one-word invocation; a ritual that takes a word gets run, one that takes willpower doesn't.

## The three rituals

### Capture (many times a day, seconds each)

Any idea, link, or loose fact goes to the inbox (`Ideas/` or `_inbox/`) as its own tiny note: title, a paragraph, date. **Capture is not filing** — no deciding where it belongs, no formatting. The only rule is that it lands in the designated place instead of a random file, a chat scrollback, or nowhere.

### Wrap-up (end of every work session, ~2 minutes)

The write-back protocol from `efficiency.md`, made a habit:

1. Update the unit's hub **Current focus** — replace what's stale; it describes *now*, not history.
2. Append significant decisions to the decision log (what / why / alternatives).
3. Bump `updated:`; fix the index row if status changed.
4. If the session followed a procedure note and reality disagreed with it, fix the note now.

This is the single highest-leverage ritual: it makes freshness a side effect of finishing work. Wire it into agent entry contracts too ("after significant work, run wrap-up"), so agents maintain the workspace as they use it.

### Drift audit (weekly-to-monthly, ~15 minutes — automate the finding, hand-judge the fixing)

Sweep for decay; each check is mechanical enough for a script or an agent:

- **Stale hubs:** active-status hubs whose `updated:` is older than the unit's real activity (compare against repo commit dates where `repo:` exists).
- **Inbox pressure:** count inbox items; process or archive until it's near zero. A growing inbox is capture working and filing failing.
- **Orphans:** notes no other note links to — link them in or archive them.
- **Broken links:** links to renamed/missing notes.
- **Index truth:** every index row's status matches its hub; every hub has an index row.
- **Duplicate facts:** new copies of things that have a canonical note (grep for suspects like deploy commands, credentials locations, API hosts).
- Re-run the **cold-start test** (`efficiency.md`) on the standard questions; investigate any score that got worse.

## Rescuing an existing mess (migration triage)

For a workspace being *rescued* rather than built fresh, resist the full rewrite. Triage per item, fast, in this order:

1. **Keep & place** — obviously alive: move to its taxonomy home, add frontmatter + description line, link from a hub.
2. **Merge** — a duplicate or fragment of an existing note: fold the unique parts in, reduce the rest to a link or archive it.
3. **Archive** — plausibly historical, not currently useful: `Archive/` with a one-line why. When in doubt between archive and keep, archive — retrieval from archive is cheap, attention paid to dead notes is not.
4. **Inbox** — genuinely unclassifiable right now: leave it in `_inbox/`, counted and visible.

Work in passes bounded by unit (one project, one folder), not by ambition ("this weekend I'll fix everything"). Every pass ends with the index true for what moved.

## Archive rules

- Move, never delete. Preserve the note's original name; add one line at the top: date + why it retired + what superseded it (linked).
- Archived notes keep their inbound links working (that's why we move whole notes rather than cutting content).
- The archive is excluded from hubs and the index, and agents don't read it unless a question is explicitly historical.
