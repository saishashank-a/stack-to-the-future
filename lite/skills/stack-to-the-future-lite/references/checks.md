# Self-checks

Go through every item. Each failure: fix it, or remove the item and add a flag saying it could not be drawn.

## Files
1. Every source file from the inventory appears exactly once: as a card, or in one foundation group, or listed as private/not opened.
2. No card or group lists a file that doesn't exist.

## Shape (each workflow)
3. Exactly one start stage and at least one end stage.
4. Every stage can be reached from the start, or has an `unreachable` flag.
5. Every non-end stage has an arrow out, or has a `dead_end` flag.
6. Every decision has at least two labelled arrows out.
7. Every variant starts and ends on a stage that is on the trunk or on another route.

## Evidence
8. Every stage, arrow between workflows, card hand-off, shared system and flag has at least one citation.
9. Each citation's file exists and its line range is inside the file. Re-open the lines and confirm they show what you claim.
10. A symbol named in a citation is defined or used in the cited lines.
11. Never cite lines you didn't read.

## Language
12. Stage names follow `plain-language.md`: who + verb + what, at most 60 characters, no code, no banned words (names and descriptions both).
13. Code identifiers appear only in Files columns, citations and backticks.

## Coverage
14. Every status transition found in facts appears as an arrow. Every value nothing reaches is a flagged incomplete stage.
15. Every unfinished-code fact in a drawn module has a flag.
16. A card's Stages line matches the stages its file appears on in the tables.

## Private data
17. Run the final check in `private-data.md`.
