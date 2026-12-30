# Research-Skills

Claude Code skills for scientific research, adapted from
[mattpocock/skills](https://github.com/mattpocock/skills).

| Skill | Who starts it | What it does | Adapted from |
|---|---|---|---|
| `grill-research` | you | Interviews you about a research plan, without writing any files | `grilling` |
| `grill-research-with-docs` | you | The same interview, and updates the glossary and decision records | `grill-with-docs`, `grilling` |
| `glossary` | you or Claude | Maintains `GLOSSARY.md` and records choices of method | `domain-modeling` |
| `wait-what` | you | Re-explains the last message in plain words | `wait-what` |

Planned: `check-numerics`, `literature`.

## Install

Link each skill into the personal skills folder, from the root of this repo:

    for s in skills/*/; do ln -s "$PWD/${s%/}" ~/.claude/skills/; done

Each project keeps its own `GLOSSARY.md`. The writing rule that applies to every
session is in `~/.claude/CLAUDE.md`, outside this repo.
