# Walkthrough format

Write `<root>/.atlas/walkthroughs/<path>.md` (e.g. `.atlas/walkthroughs/app/leave/service.py.md`). The reader is new to the codebase and may not be a programmer.

## Rules

- **Plain language in prose.** Say what happens in business terms ("the request is marked approved"), not code terms. Code identifiers, file names and values go in backticks.
- **Cite every claim** as `` `path:start-end symbol` `` or `` `path:line` ``. Only cite lines you read in this file.
- **Reading order.** Top to bottom, one step per meaningful block (usually a function or a branch). Skip imports unless they say something about the design.
- **No private values.** Follow `private-data.md`.
- **Use the card.** "What it's for", "Where it hands off" and "What breaks if it's gone" start from the file's card in `ATLAS.md`; correct the card only if the source clearly says otherwise, and say so.
- **End with** `<!-- mapped from <path> at <git short hash or date> -->` so a re-run can tell when it is out of date.

## Shape

```markdown
# <path>

## What it's for
<one or two sentences from the card's role, plus the workflow stages it serves>

## Step by step
### 1. <what happens, in business words>
<two to four sentences: what this part decides or does, and why it matters to people in the workflow>
`<path>:<start>-<end> <symbol>`

## Where it hands off
- <what it passes on, plain words> → <who receives it> `<citation>`

## What breaks if it's gone
<from the card, plain words>

## Open issues
- <each flag, TODO, stub or missing step touching this file, with its citation; "None found." if there are none>

<!-- mapped from <path> at <hash or date> -->
```
