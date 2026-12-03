# Decision log

This file links what the project owner asked for (in plain English) to what the code
does. The owner does not read code, so this log is how anyone (human or AI, in any
branch) can answer "why does it do this?"

## Rules for every agent working in this project
- Read this file before changing how anything behaves.
- When you implement a decision, tag the code with a comment like `D-012: <plain-English reason>`.
- When you decide something the owner never addressed and it affects what they'll
  see, add an entry with "Who decided: AI (assumed, never asked)".
- Never delete entries. When a decision changes, mark the old one
  `Status: changed by D-0xx` and add a new one.
- Quote the owner's real words, briefly, with where they came from (an `intake/`
  answers file and question id, or "chat, <date>").
- When asked "why does it do this?": find the code, find its `D-` tags, read the
  entries here, and answer in plain English. Say whether it was asked for,
  delegated to the AI, or assumed by the AI. If nothing here covers it, say so.

## Entry format
```
## D-000 · Short title
- Status: active | changed by D-0xx | dropped
- Date:
- Who decided: <owner> (answered) | AI (owner said "let AI decide") | AI (assumed, never asked)
- Owner's words: "..." (source)
- What it means:
- Why:
- Where in the code:
```

---

