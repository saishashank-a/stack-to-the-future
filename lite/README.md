# Stack to the Future Lite

> Where we're going, we don't need docs.

Turns a codebase into an anatomy atlas: one Markdown file with a plain-language diagram for each business workflow (Mermaid, so it renders on GitHub, GitLab and in VS Code), the code that does each step as labels, a card per file, a foundation list for plumbing, and flags for unfinished work.

This is the instructions-only edition of [Stack to the Future](https://github.com/saishashank-a/stack-to-the-future). It ships no scripts and installs nothing: Claude reads your repository with its normal tools and follows the skill's instructions.

## Install

```
/plugin marketplace add saishashank-a/stack-to-the-future
/plugin install stack-to-the-future-lite@stack-to-the-future
```

## Use

```
/stack-to-the-future-lite            # map the current repository
/stack-to-the-future-lite path/to/repo
/stack-to-the-future-lite walkthrough app/leave/service.py
```

Output goes to `<repo>/.atlas/ATLAS.md` (plus `facts.md` and `walkthroughs/`).

## Lite or full?

| | Lite | Full |
|---|---|---|
| Install | nothing | needs `uv`, runs Python scripts |
| Scanning | Claude reads files | parser plus framework adapters |
| Hiding private values | Claude follows written rules | scripts scrub values, renderer refuses to write any |
| Checking | Claude self-checks a list | validator rejects bad drafts |
| Output | Markdown + Mermaid | HTML viewer, Excalidraw, `.lal` |
| Same result each run | no | yes |

Use the full edition on large repositories or when the atlas will be shared widely.

## Privacy

Everything stays on your machine in `<repo>/.atlas/`. The plugin sends nothing to its author or any third party and has no telemetry or server. Claude is told never to open private files (such as `.env`, key files and credential stores) and never to copy private values into the atlas, and to re-check the output before finishing. This is an instruction, not a guarantee enforced by code: review `ATLAS.md` before sharing it. Your conversation with Claude is covered by Anthropic's own privacy policy.

## License

MIT
