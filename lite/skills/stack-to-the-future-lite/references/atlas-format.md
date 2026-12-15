# ATLAS.md format

One Markdown file, sections in this order. Citations are always backticked `path:start-end` (or `path:line`), optionally followed by a symbol name: `` `app/leave/service.py:13-19 choose_route` ``.

````markdown
# <Project name> atlas

Mapped <YYYY-MM-DD> by Stack to the Future Lite. Languages: <...>. Frameworks: <...>.

<One plain paragraph: what this software does for the people who use it.>

## Overview

```mermaid
flowchart LR
  leave["Leave requests"] -->|"approved leave"| payroll["Payroll"]
  classDef foundation opacity:0.4
```
<One node per business module; arrows are handoffs between workflows, labelled in plain words. Modules not drawn yet get `:::foundation`.>

## Workflow: <name in business words>

<Two or three sentences: who starts it, what decides the route, how it ends.>

```mermaid
flowchart LR
  submit(["Employee asks for time off"]) --> route{"Decide if it needs approval"}
  route -->|"1 day or less"| auto["Days come off balance"]
  route -->|"everything else"| mgr["Manager approves or declines"]
  mgr -->|"declined"| done(["Employee is told"])
  mgr -->|"approved"| auto
  auto --> done
```

| Stage | Who | Files (type) | Evidence |
|---|---|---|---|
| Employee asks for time off | Employee | `routes.py: submit_leave` (owner), `schemas.py: LeaveIn` (helper) | `app/leave/routes.py:10-24 submit_leave` |

Variants (only when one decision sends the same request down routes that later rejoin):
- **<variant name>** - <condition in plain words>. Route: <stage> → <stage> → <stage>.

## Shared systems

| System | Files | Used by | Evidence |
|---|---|---|---|

## File cards

### `<path>`
- **Role:** <one plain line, max 140 characters>
- **Type:** <owner / helper / shared system>
- **Stages:** <workflow: stage, ...>
- **Hands off to:** <who receives what, plain words> `<citation>`
- **What breaks if it's gone:** <effect a user would notice>

## Foundation

| Group | Files |
|---|---|
| Settings | `app/core/config.py`, ... |

## Flags

| Kind | Where | What | Evidence |
|---|---|---|---|
| missing_transition | Workflow: Leave / "Payment is sent" | Planned but not built: nothing ever marks leave as paid. | `app/leave/models.py:8-14 LeaveStatus` |

## Locked by you

<Corrections the user gave at a checkpoint, copied unchanged on every re-run. "None yet." if empty.>
````

## Mermaid rules

- Shapes: start and end `(["..."])`, step `["..."]`, decision `{"..."}`.
- Node ids are short slugs; the visible text is the plain stage name in double quotes. Never put code identifiers in node text: they go in the table's Files column.
- Direction `flowchart LR`. One diagram per workflow. Keep variants on the same diagram and mark their arrows with the variant name in the label.
- Unfinished stages: dashed outline with `classDef incomplete stroke-dasharray: 5 5` and `:::incomplete` on the node.
- Escape `"` inside labels as `#quot;`. No HTML in labels.

## Contribution types and cards

- Every file on a stage gets exactly one type from `contribution-types.md`.
- Exactly one card per business file. Foundation files get no card; each goes in exactly one foundation group.
