## Decision log (read this first)

This project keeps a plain-English decision log in `DECISIONS.md` at the project root.
The owner doesn't read code, so the log is the link between what they asked for
and what the code does.

- Read `DECISIONS.md` before changing how anything behaves.
- Tag code that implements a decision with a comment like `D-012: <plain-English reason>`.
- Log any decision you make that the owner never addressed, as "AI (assumed, never asked)".
- Never delete log entries; mark them "changed by D-0xx" and add a new one.
- Original questionnaire answers live in `intake/*-answers.txt`. Never edit those.
- When asked "why does it do this?": find the code, find its `D-` tags, read the
  entries, and explain in plain English whether it was asked for, delegated to the
  AI, or assumed by the AI. If nothing in the log covers it, say so plainly.
