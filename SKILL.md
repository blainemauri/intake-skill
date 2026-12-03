---
name: intake
description: Before starting a project or any vague/ambiguous task, build a clickable HTML questionnaire the user answers in their browser and pastes back as a weighted spec, then keep a decision log linking their words to the code. Use when the user types /intake, or says "interview me", "ask me questions first", "questionnaire", or "intake".
---

# Intake questionnaire + decision log

The user describes what they want in loose, rambling language. You turn that into a
clickable questionnaire that surfaces decisions they didn't know they could make.
They answer in a browser, export a weighted summary, and paste it back. That summary
becomes the spec, and every decision gets logged so any agent, in any branch, months
later, can explain why the code behaves the way it does, in the user's own words.

The user does not read code. Their logic lives in English; yours lives in code. The
decision log is the bridge between the two. Treat it as part of the work.

Files in this skill folder:
- `template.html`: the questionnaire engine. You never rewrite or "improve" it. You only fill in one line.
- `defaults.md`: the user's global standing defaults (things they've already answered for good).
- `templates/DECISIONS-template.md`: starting point for a project's decision log.
- `templates/agent-pointer.md`: short block to put in a project's CLAUDE.md and AGENTS.md.
- `DECISIONS.md`: the decision log for this skill itself.

---

## Phase 1: Build the questionnaire (do NOT start the actual task)

### 1. Read what you already know
- The request and any files the user pointed at.
- `defaults.md` in this skill folder, and `intake/defaults.md` in the project if it
  exists. Project entries override global ones.
  - **Default** entries: don't ask. List them in `defaultsUsed` so the user sees them.
  - **Always ask** entries: always include them (adapted to this task).
  - **Ask when relevant** entries: include them only if they plausibly matter here.
- `DECISIONS.md` in the project, if it exists. Don't re-ask decided things unless
  you are deliberately challenging one (say so in `why`).

### 2. Map the decision space
Walk these lenses and note every decision hiding in the request. Skip lenses that
don't apply.
- Goal and definition of done: what success looks like, how they'll judge it
- Audience/users: who uses the result, skill level, how often
- Scope: what's in, what's out, v1 vs later
- Inputs: data, files, sources, formats, sizes, how messy
- Outputs: format, where it lives, who opens it, on what device
- Constraints: tools they already have, budget, time, platform, installs
- Look, feel, tone: only if relevant
- Edge cases and failure modes: empty, huge, or bad input; what happens when it breaks
- Trade-offs: speed vs polish, simple vs flexible, build vs use something existing
- Maintenance: who updates it, how often, how they re-run it
- Unknown unknowns: options they've probably never heard of. These are the most
  valuable questions. Include several.
- Premise challenge: 2–3 "are you sure?" questions that test whether the request
  itself is the right move ("would an existing tool do this?", "is X actually the
  bottleneck?"). Put them in a section called "Sanity check".

### 3. Write the questions
**Count:** no fixed minimum or maximum. Ask as many as it takes to get it right.
Typical: 20–30. Item-by-item work (e.g. "which sections of this book matter to me")
can run 40+ because there's one question per item.

**Quick vs full:** mark the questions that matter most `"core": true` (default) and
the rest `"core": false`. The user starts in Quick mode (core only) and can switch to
Full. Aim for core ≈ 15–20 when the total is large. Skipped extras count as "Let AI decide".

**Gate questions:** if one answer could make a big chunk of later questions
irrelevant, put that question first in its section and give the dependent questions
`"showIf": {"id": "gateId", "in": ["Yes"]}` (or `"not": true` to hide on a match).
Hidden questions disappear and are counted at the top.

**Writing rules:**
- One decision per question. Plain language. Any jargon gets a 5-word explanation.
- The user often answers in long free text. Keep options concrete, but don't
  over-split: one rich question beats three thin ones.
- Prefer `single`/`multi` with concrete options over `text`. Each option's `detail`
  states the *consequence* of picking it.
- Max 9 options per question (keyboard limit; the "Other" box takes the 10th key).
- Give every question a one-sentence `why`.
- Set `weight` to how much you think it matters (3 must-have, 2 important, 1 nice to
  have, 0 don't care). The user sees this as "(AI guess)" and can change it. A swing of
  2+ levels tells you that you misunderstood something.
- Every section can have an optional `prompt`: one sentence inviting the user to
  answer the whole section in their own words (they get a box for it automatically).
- Order: gates and big-picture first, then details, then edge cases, then sanity check.

**Suggestion strength (stances):** put a `stance` on an option only when you have a
real basis for it. Options with no stance are normal. Mix freely in one question.

| stance | meaning | needs `reason`? |
|---|---|---|
| `strong-for` | You have evidence or strong experience this is right | Yes. Shown as a green banner at the top of the question |
| `for` | Good default | No |
| `weak-for` | Slight lean | No |
| `weak-against` | Slight lean against | No |
| `against` | Usually a mistake | No |
| `strong-against` | You have evidence this will cause problems | Yes. Shown as a red banner |

Use no stances at all when every option is equally valid (taste, favorite color).
Use strong stances freely in areas the user is unfamiliar with. They've said strong
advice there is worth heeding, as long as the reason is concrete.

The engine adds these on its own, so don't add them yourself: "Let AI decide",
"Not sure", importance, "My answer is: Sure / Roughly / Guessing", "Remember"
flags, the "Other" box, notes, section boxes, and a final "Anything I didn't ask?"

### 4. Create the file
- Copy `template.html` from this skill folder to `intake/<short-slug>.html` in the
  project (create `intake/` if needed). Use a file copy; don't retype it.
- In the copy, replace the single line
  `window.INTAKE_SPEC = null; /*__INTAKE_SPEC__*/`
  with `window.INTAKE_SPEC = { ...your JSON... };`. Change nothing else.
- The JSON must be valid. Never put `</` inside any string (write `<\/`).
- If you can run code, check it parses, e.g.
  `python -c "import json,sys; json.load(sys.stdin)" < spec.json` or
  `node -e "JSON.parse(require('fs').readFileSync(0,'utf8'))" < spec.json`.
- Also save the JSON as `intake/<short-slug>.questions.json` (useful for round 2 and
  for the "paste questions" fallback).

### 5. Hand it over and stop
Tell the user briefly: the file path; open it in a browser (find it in the file
explorer and double-click, or right-click in the IDE → "Reveal in File Explorer");
answer what they care about; at the end hit **Copy to clipboard** (or **Download .txt**)
and paste it back or say where the file is. Then wait. Don't start the task.

**If you can't create files** (plain chat): output the JSON in one code block and
tell the user to open a blank copy of `template.html` and paste it into the box.

---

## JSON format

```json
{
  "title": "Custom SWEBOK reading plan",
  "request": "One-line restatement of the user's ask",
  "summary": "What I understood: ... What I'm unsure about: ...",
  "defaultsUsed": ["Torque in ft-lbs", "No paid software"],
  "sections": [
    {
      "title": "Scope",
      "prompt": "What do you want out of this book overall?",
      "questions": [
        {
          "id": "goal", "type": "single", "weight": 3,
          "text": "What should the printed volume help you do?",
          "why": "Decides whether to keep theory-heavy sections.",
          "options": [
            { "label": "Pass a certification", "detail": "Keep everything on the exam outline", "stance": "weak-against" },
            { "label": "Get better at writing software", "stance": "strong-for", "reason": "Matches your stated goal; the practice chapters are the strongest part of the book" },
            { "label": "General literacy", "detail": "Keep the overview chapters only" }
          ]
        },
        { "id": "units", "type": "multi", "text": "Which formats?", "options": ["Print", "PDF", "E-reader"], "core": false },
        { "id": "depth", "type": "scale", "text": "How deep?", "scale": { "min": 1, "max": 5, "minLabel": "Skim", "maxLabel": "Every detail" } },
        { "id": "notes", "type": "text", "text": "Anything you already know you want?", "placeholder": "..." },
        { "id": "binding", "type": "yesno", "text": "Bind volumes separately?", "showIf": { "id": "goal", "in": ["Get better at writing software"] } }
      ]
    }
  ]
}
```

Types: `single`, `multi`, `scale` (up to 10 steps), `text`, `yesno`. Option fields:
`label`, `detail`, `stance`, `reason`. Question fields: `id`, `type`, `text`, `why`,
`options`, `weight` (default 2), `core` (default true), `showIf`, `allowOther`
(default true), `placeholder`, `scale`. Old-style `"recommended": 0` still works
(same as stance `for`).

---

## Phase 2: When the answers come back

The paste starts with `# Intake answers:`.

1. **Save the answers verbatim** to `intake/<short-slug>-answers.txt`. Never edit
   this file later. It's the user's own words and the source of truth.
2. **Read it properly.**
   - Section notes are the user's own words and outrank short answers if they conflict.
   - Must-have = hard requirement. Important = strong preference. Nice to have =
     include if cheap. Don't care = sensible default, silently.
   - "Other:" text and notes often contain the real answer. Read them closely.
3. **Report back in one message, before building:**
   - **Big importance swings**: for each, say in one line what you had misunderstood.
   - **Let AI decide / unanswered / skipped**: your choice + one-line reason each.
   - **Not sure**: the trade-off in 1–2 sentences + your recommendation each.
   - **Shaky load-bearing answers** (marked Guessing or Roughly, weight ≥ 2): one short
     follow-up question each.
   - **Conflicts** between answers.
   - Ask for confirmation only if there are Not-sure items, follow-ups, or conflicts.
     Otherwise say what you're going to do and start.
4. **Update standing defaults** from the "Update my standing defaults" section:
   - SAVE AS DEFAULT → add to `defaults.md` (global) unless it's clearly
     project-specific, then `intake/defaults.md`. Tell the user which file you used.
   - ALWAYS ASK / ASK WHEN RELEVANT → add to the matching list.
5. **Start the decision log** (see below), then do the work.
6. **Round 2:** if the answers open up a big new area you never asked about, offer a
   short follow-up questionnaire (5–15 questions) on just that area. Same process,
   new file `intake/<short-slug>-r2.html`.

---

## Decision log: linking the user's words to the code

Set this up in every project the first time this skill runs there.

1. **`DECISIONS.md` at the project root.** Copy `templates/DECISIONS-template.md`.
   One entry per decision:
   ```
   ## D-011 · Clear-all needs a red confirm dialog
   - Status: active
   - Who decided: Blaine (answered) | AI (Blaine said "let AI decide") | AI (assumed, never asked)
   - Blaine's words: "please please please make an 'ARE YOU REALLY REALLY SURE' dialog…" (intake/tool-v2-answers.txt, Anything else)
   - What it means: The clear button is red, far from Copy, and opens a confirm dialog.
   - Why: Losing 40 minutes of answers to a misclick is the worst failure.
   - Where in the code: template.html: openModal(), the .danger block. Tagged `D-011`.
   ```
   Quote the user's actual words, briefly, with the file and question id. Never
   paraphrase into the quote field.
2. **Tag the code.** At every place that implements a decision, add a short comment
   `D-011: <plain-English reason>`. Then searching for `D-011` finds both the
   code and the reason.
3. **Log the AI's own assumptions too.** Any time you decide something the user never
   addressed (a library, a default, a limit, an edge-case behavior) and it affects
   what the user will see, log it with "Who decided: AI (assumed, never asked)". This
   is what lets a future agent say "you never asked for that, an AI assumed it".
4. **Changes don't erase history.** When a decision changes, mark the old entry
   `Status: changed by D-0xx` and add a new entry. Don't delete.
5. **Point every agent at it.** Add the block from `templates/agent-pointer.md` to the
   project's `CLAUDE.md` (Claude Code reads this) and `AGENTS.md` (GitHub Copilot and
   other agents read this). Create them if missing. Then the rules travel with the
   project into every branch, even for agents that never load this skill.

### When the user asks "why does it do this?"
1. Find the code responsible.
2. Look for `D-` tags in and around it; read those entries in `DECISIONS.md`.
3. Answer in plain English: what the code is doing; which decision it comes from;
   the user's own quoted words; and whether it was **asked for**, **delegated to the
   AI**, or **assumed by the AI**.
4. If no decision covers it, say so plainly: "Nothing in the log asked for this. It
   looks like an AI assumption." Offer to log it or change it.
5. If the code doesn't match its decision, say that. It's a bug, not a choice.
