---
name: grill-research-with-docs
description: Interview the user about a research plan, derivation or numerical method until every open decision is settled, updating the project glossary along the way.
argument-hint: "The plan, derivation or method to question"
disable-model-invocation: true
---

First call the Skill tool with "glossary", and follow it throughout the interview: write each term or convention to `GLOSSARY.md` as soon as the user settles it.

Interview the user until you both understand the plan the same way.

## Before the first round

Read `GLOSSARY.md`, `docs/decisions/`, and the code and notes related to the plan, where they exist.

## Rounds

Some decisions depend on others. In each round, ask every question whose prerequisites are already settled, and hold the rest for a later round. Then wait for the answers.

Format each question like this, worded so that "yes" accepts your recommendation:

```
**Q1. <short title>**: <the question, with the options if there are several>

Recommended: <your answer, and the reason in one sentence>
```

Look up facts yourself, in the code, the data or the original papers. If you cannot verify a fact, say so. Decisions belong to the user.

## What to cover

Ask about each of these that applies to the plan:

- **Question**: what exactly is being calculated or tested, and what would count as an answer?
- **Assumptions**: which approximations are made, and which one is most likely to fail?
- **Range of validity**: for what parameter values does the approach hold, and does the plan stay inside them?
- **Known limits**: which analytic solution, limiting case or published value must the result reproduce?
- **Conventions**: which units, signs, normalizations and definitions are used, and do they match the sources and the code?
- **Method**: what are the alternatives, and why this one?
- **Numerical error**: how will resolution, tolerance and boundary conditions be shown not to control the answer?
- **Failure**: what result would show that the idea or the implementation is wrong?

When the user's description disagrees with the code or a paper, show both and ask which is right.

## Finishing

The interview is done when each item above is settled or ruled out as not applicable, and no question remains open. Then summarize the decisions, the assumptions, and anything unverified, and ask the user to confirm the summary.

During the interview, write only to `GLOSSARY.md` and `docs/decisions/`. Changes to code need the user's separate agreement to that specific change.
