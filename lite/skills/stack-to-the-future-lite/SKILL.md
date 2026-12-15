---
name: stack-to-the-future-lite
description: Map a codebase into an "anatomy atlas" - plain-language business workflow diagrams per module (Mermaid), with source files as labels on each stage, a card per file, a foundation list for plumbing, and flags for unfinished code. Use when the user asks to map, explain, document or onboard onto a repository's workflows, or runs /stack-to-the-future-lite.
---

# Stack to the Future Lite

> Where we're going, we don't need docs.

This is the instructions-only edition. There are no scripts: you do the scanning, drafting and checking yourself with your normal file tools. `<root>` is the repository (the user's path, default the current directory). Everything you write goes in `<root>/.atlas/`.

**Read first:** `references/private-data.md`. Its rules apply to every step, every file you read and every line you write.

## Workflow

1. **Preflight.** Tell the user everything stays in `<root>/.atlas/` and that this edition has no automatic scrubbing: you follow the private-data rules yourself. If `<root>/.atlas/ATLAS.md` exists, this is a re-run (step 8).
2. **Inventory.** List source files (skip `.git`, dependency folders, build output, lockfiles, generated code, and every file `references/private-data.md` says not to open). Record path, language and line count. On a large repo (over ~400 source files), tell the user and ask which top-level folders to map first.
3. **Facts.** Follow `references/frameworks.md` for each framework you find. Collect, each with `path:start-end`:
   - entry points (routes, pages, CLI commands, scheduled or queued jobs, event listeners)
   - status fields and the transitions between their values
   - permission checks (role checks, 401/403, ownership tests)
   - data models
   - unfinished code: `TODO`, `FIXME`, stubs, `NotImplementedError`, `raise`/`throw` "not implemented", empty handlers, a status value nothing ever sets
   Write them to `<root>/.atlas/facts.md` as short bullet lists. Only list what you actually read.
4. **Group.** Split files into modules (one per top-level package or app folder). Mark each module `business` (it carries a workflow people would recognise) or `foundation` (settings, database connection, start-up wiring, empty init files, shared utilities with no business meaning). Anything used by stages in more than one workflow is a shared system.
5. **Outline checkpoint.** Before drafting, show the user a short outline: modules, their role, the workflows you plan to draw (one line each, in business words). Ask "looks right?" and apply corrections. Corrections are locked: record them in `ATLAS.md` under "Locked by you" and never change them on later runs.
6. **Draft.** Write `<root>/.atlas/ATLAS.md` following `references/atlas-format.md` exactly. Use `references/plain-language.md` for every stage name and `references/contribution-types.md` for every file on a stage. Read the code before naming anything.
7. **Check.** Go through `references/checks.md` item by item against your draft. Fix what fails and check again, up to 3 rounds. Anything still failing: remove it or turn it into a flag that says it could not be drawn, and tell the user.
8. **Re-run.** If `ATLAS.md` exists: compare each file's line count and the `git log` / `git diff` since the date at the top of `ATLAS.md`. Redo only workflows and cards citing files that changed, plus new files. Copy everything under "Locked by you" unchanged; if a locked item now looks wrong, show it to the user and ask, never edit it yourself.
9. **Report.** Give the user the path to `ATLAS.md` (Mermaid renders on GitHub, GitLab, VS Code and most Markdown viewers), the number of flags with the top few in plain words, and offer "walk me through <file>" for any file.

## Walkthroughs (on demand)

Never generated upfront. Trigger: "walk me through <file>", "explain <file> step by step", "what does <file> do", or `/stack-to-the-future-lite walkthrough <file>`.

1. If the file is one `references/private-data.md` says not to open, say so and stop.
2. Read the file and its card in `ATLAS.md`.
3. Write `<root>/.atlas/walkthroughs/<path>.md` following `references/walkthrough.md`.
4. Check every citation against the file (the lines exist and say what you claim). Fix or remove claims you can't cite.
5. Tell the user the path and give a three-line summary. Don't paste the whole walkthrough unless asked.

## Limits of this edition

Be honest with the user about these when it matters:
- No automatic scrubbing of private values: you follow the rules in `references/private-data.md` yourself.
- Framework detection is by reading, not parsing, so dynamic wiring (routes built in loops, plugins registered by string) can be missed. Flag what you suspect is missing instead of guessing.
- Two runs on the same code can name things differently. Locked items keep the user's wording.
