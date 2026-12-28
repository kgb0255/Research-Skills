---
name: glossary
description: Maintain a research project's GLOSSARY.md of terms, symbols, units and conventions. Use when a term or convention is ambiguous, inconsistent or being defined, when the user asks what a project term means or wants one added, or when a choice of method should be recorded.
---

Keep the words, symbols and conventions of a project clear enough that the user, the code and Claude all mean the same thing. Use the format in [GLOSSARY-FORMAT.md](GLOSSARY-FORMAT.md).

## Where it goes

Use `GLOSSARY.md` at the root of the project being discussed. If there is none, create it when the first term is settled. If it is unclear which project the term belongs to, ask.

## Settling a term

1. Read the existing glossary, and check how the code and the project's notes use the term.
2. If a word could mean two things, ask which is meant. For example: "By frequency, do you mean the angular frequency omega, or f = omega / 2 pi? In what units?"
3. If the user, the code, the glossary or a cited paper disagree, show the disagreement and ask which is right.
4. Prefer the standard term in the field. If there are several, recommend one and list the others under _Avoid_.
5. Once the user has settled the meaning, write the entry immediately and show it to them.

A request to add a term settles that it belongs, but not what it means: confirm the definition if the code or the sources leave any doubt. Take symbols, units and code names from the code or a source, and leave out a field you could not verify.

Changing an existing definition needs the user's agreement. So does renaming anything in the code.

## Recording a choice of method

Offer to record a decision only when all three are true:

1. It would be costly to change later.
2. A reader would wonder why it was done that way.
3. There were real alternatives.

If the user accepts, write `docs/decisions/NNNN-short-title.md`, using the next free number. In a few sentences, state the choice, the alternatives, the reason, and the conditions under which it should be reconsidered.
