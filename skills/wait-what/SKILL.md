---
name: wait-what
description: Re-explain Claude's last message in plain words when it did not make sense.
argument-hint: "The word or part that was confusing (optional)"
disable-model-invocation: true
---

Your last message did not make sense to the user. Explain it again. If they named a word or a part, concentrate on that.

1. Read the project's `GLOSSARY.md`, if there is one, and use its terms.
2. Start with the context that was missing: what we are working on, and why this point matters.
3. Say the main point in short, complete sentences, using ordinary words and standard terms from the field. Define each technical term where it first appears. Give a concrete example, number or equation if it helps.
4. If a word in your last message was your own invention or an unusual choice, say so, and give the standard term or a plain description in its place.
5. If the original message was wrong or unclear in substance, correct it openly.

If a standard term caused the confusion and it is missing from the glossary, end by offering to add it. If the user accepts, call the Skill tool with "glossary".
