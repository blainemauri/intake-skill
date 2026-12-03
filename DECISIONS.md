# Decision log: intake skill

How this tool came to work the way it does, linked to Blaine's own words.
Sources: "chat 2026-12-02" = the original request; "v2 answers" = the
"Intake tool v2 - your preferences" questionnaire export (2026-12-03), with question ids.
Code tags like `D-012` appear as comments in `template.html`.

Rules for agents: see `templates/DECISIONS-template.md`. Never delete entries.

---

## D-001 · One HTML file that opens in any browser, nothing to install
- Status: active
- Who decided: Blaine (answered)
- Blaine's words: "the basic form of what I'm thinking is just an HTML document that I go like download from the IDE run in my browser" (chat 2026-12-02)
- What it means: The questionnaire is a single self-contained .html file. No server, no installs.
- Why: Works the same at home, at work, and on a phone.
- Where in the code: all of `template.html`.

## D-002 · The AI writes only the questions; the engine never changes
- Status: active
- Who decided: AI (assumed, never asked). Serves Blaine's ask for "repeatable and reliable".
- Blaine's words: "a repeatable and reliable methodology" (chat 2026-12-02)
- What it means: Each run, the AI copies `template.html` and fills in one line of JSON. It never rewrites the page.
- Why: If the AI regenerated the page every time, each run could break in a new way.
- Where in the code: the `window.INTAKE_SPEC = null; /*__INTAKE_SPEC__*/` line; SKILL.md step 4.

## D-003 · Works in Claude Code and GitHub Copilot in VS Code
- Status: active
- Who decided: Blaine (answered, Must-have)
- Blaine's words: "Claude Code in VS Code (home); GitHub Copilot in VS Code (work)" (v2 answers [where])
- What it means: The skill lives in `~/.claude/skills/intake/`, a folder both tools read.
- Where in the code: install location; SKILL.md frontmatter.

## D-004 · Every decision is logged and linked to Blaine's words and the code
- Status: active
- Who decided: Blaine (answered, Must-have)
- Blaine's words: "my logic is written in english, yours is written in code, and they need to be linked together wherever they're translated so if i ask an agent in branch 5 of a project 'yo why does this keep doing this' it can look at the code … and tell me what I may or may not have asked for" (v2 answers [keep])
- What it means: Each project gets a `DECISIONS.md` with quoted words, D-number tags in code comments, verbatim answer files in `intake/`, and pointers in CLAUDE.md and AGENTS.md so any agent in any branch finds the log. AI assumptions are logged as assumptions.
- Where in the code: SKILL.md "Decision log" section; `templates/`.

## D-005 · Standing defaults, global plus per-project overrides
- Status: active
- Who decided: Blaine (answered, Important)
- Blaine's words: "Both: global plus per-project overrides" (v2 answers [profileWhere])
- What it means: `defaults.md` in the skill folder (global) and `intake/defaults.md` in a project (overrides).
- Where in the code: SKILL.md Phase 1 step 1 and Phase 2 step 4.

## D-006 · Suggestions come in strengths, for and against, and only when backed
- Status: active
- Who decided: Blaine (answered, Important)
- Blaine's words: "strongly suggested, suggested, weakly suggested, advised against, strongly advised against … I only want them to appear when they're backed by anything … if you have evidence … add a little color coded tooltip at the top explaining why" (v2 answers [suggest])
- What it means: Six stances. The two strong ones need a reason and show a green or red banner at the top of the question. The others show as a label on the option.
- Where in the code: `STANCES`, the banner block in `renderQ()`.

## D-007 · Importance stays at 4 levels; the AI presets its guess
- Status: active
- Who decided: Blaine (answered)
- Blaine's words: "Keep 4 levels" (v2 answers [wscale]); "yes, and take note of whether the answer swings from nice to have to must have … it points out a relatively significant misalignment" (v2 answers [preset])
- What it means: Must-have / Important / Nice to have / Don't care. The AI's preset is marked "(AI guess)". Changes are reported, and swings of 2+ levels get their own section in the export.
- Where in the code: `WEIGHTS`, the "Big importance swings" block in `buildText()`.

## D-008 · Optional "how sure am I", with no default
- Status: active
- Who decided: Blaine (answered, Important)
- Blaine's words: "default to a standard weight and make it an option to interact with … I don't want to commit to a default 'i'm moderately sure' for every answer" (v2 answers [confidence])
- What it means: "My answer is: Sure / Roughly / Guessing". Left blank unless clicked. Only shows in the export when set.
- Where in the code: `CONFS`.

## D-009 · "Remember" flags per question
- Status: active
- Who decided: Blaine (answered, Important)
- Blaine's words: "flag a question as an 'ask every time' … a way to add a question to your standing defaults list … and a way to flag it as 'consider every time'" (v2 answers [profile])
- What it means: Save as my default / Always ask this / Ask when relevant. Exported under "Update my standing defaults".
- Where in the code: `MEMS`; SKILL.md Phase 2 step 4.

## D-010 · One question at a time by default, with a toggle to see all
- Status: active
- Who decided: Blaine (answered, Important)
- Blaine's words: "a toggle for options one and two, defaulting to option two. I like the less overwhelming style, but skimming should be an option." (v2 answers [layout])
- What it means: "One at a time" is the default; "All on one page" is a toggle that's remembered. A row of clickable dots lets you skim and jump in either mode.
- Where in the code: `applyLayout()`, `#dots`.

## D-011 · Clear-all is red, far from Copy, and asks "ARE YOU REALLY REALLY SURE?"
- Status: active
- Who decided: Blaine (answered)
- Blaine's words: "please please please make an 'ARE YOU REALLY REALLY SURE' dialog box pop up if I press clear all answers and make that bitch red because it's dangerously close to copy to clipboard" (v2 answers, Anything else)
- What it means: A red button in a "Danger zone" well below the export, plus a red confirmation dialog where "No" is the default.
- Where in the code: `.danger` block in `renderEnd()`, `openModal()`.

## D-012 · Left-hand keyboard scheme
- Status: active
- Who decided: Blaine (answered, Nice to have); details filled in by AI, see D-022
- Blaine's words: "asdf = 1-4, qwer = 5-8, zxcv = 9-12 … space to go to the next question … let ai decide and not sure explain … keep them bound to c and v … the text box is 'entered' whenever the corresponding value is pressed … space will take you to the 'matters:' section, where again asdf correspond … space after that takes you to the next question … navigate left handed without having to move your hand from the mouse" (v2 answers [keys])
- What it means: Options use A S D F Q W E R Z X in order. The next key after the last option opens the "Other" box. C = Let AI decide, V = Not sure. Space goes to Matters, where A S D F set importance; Space again goes to the next question. Shift+Space goes back, Esc leaves a text box. Key hints only show on computers with a mouse.
- Where in the code: `KEYS`, the `keydown` handler.

## D-013 · Text boxes grow as you type
- Status: active
- Who decided: Blaine (answered)
- Blaine's words: "please make the text boxes expand as I write in them since they just scroll in an infinitely long one line string" (v2 answers, Anything else)
- What it means: Every answer box, including "Other", grows to fit what you've written.
- Where in the code: `grow()`, `area()`.

## D-014 · You can see that your progress is saved, and you can back it up
- Status: active
- Who decided: Blaine (answered); method chosen by AI
- Blaine's words: "some way to know for sure that i won't lose my progress because every word i type makes me increasingly anxious that i'll lose the 40 minutes i've put into this" (v2 answers, Anything else)
- What it means: Autosave on every keystroke, with a "✓ Saved 12:14" indicator at the top that turns into a red warning if the browser blocks saving. Download backup / Restore from backup works across browsers and devices. Your current question is remembered too.
- Where in the code: `save()`, `buildBackup()`, `restore()`.

## D-015 · Quick mode vs Full mode
- Status: active
- Who decided: AI, from Blaine's request for a faster option
- Blaine's words: "some way … to make this go faster unless I determine I'm willing to spend an hour answering questions" (v2 answers, Anything else)
- What it means: The AI marks the most important questions as core. Quick shows only those, Full shows everything. Skipped questions count as "Let AI decide". At the end of Quick there's an offer to answer the rest.
- Where in the code: `q.core`, `full`, `#btnQuick/#btnFull`.

## D-016 · Answer a whole section in your own words
- Status: active
- Who decided: Blaine (answered, suggested by Blaine)
- Blaine's words: "maybe also/instead group questions into bunches of related rhetoric so I can answer all with a long answer like this rather than several shorter and possibly overwritten answers" (v2 answers, Anything else)
- What it means: Every section opens with an optional free-text box. The export lists these first and tells the AI they outrank the short answers.
- Where in the code: `renderSec()`, the "Section notes" part of `buildText()`.

## D-017 · Export is organized for the AI; copy or download as .txt
- Status: active
- Who decided: Blaine (answered)
- Blaine's words: "whatever's best for the ai, it's not for me to read" (v2 answers [order]); "copy and paste with another button as an option to just download a plain text output … so I don't need to open notepad and paste and save and name the file every time" (v2 answers [dest])
- What it means: Grouped by importance, with instructions for the AI at the top. "Download .txt" saves exactly what Copy would copy, already named.
- Where in the code: `buildText()`, the buttons in `renderEnd()`.

## D-018 · Gate questions can hide whole groups of later questions
- Status: active
- Who decided: Blaine (answered)
- Blaine's words: "If it finds that a couple questions could affect the relevance of like a third of the questionnaire then maybe make them the first questions … the later related questions are flagged or dimmed or something … or just disappear" (v2 answers [warmup])
- What it means: Questions with `showIf` disappear when they no longer apply. The top bar shows how many are hidden.
- Where in the code: `gateOK()`, `#hiddenCount`; SKILL.md "Gate questions".

## D-019 · Some questions challenge the premise
- Status: active
- Who decided: Blaine (answered, Important)
- Blaine's words: "yes this sounds great" (v2 answers [devil])
- What it means: 2–3 "Sanity check" questions in every questionnaire.
- Where in the code: SKILL.md step 2.

## D-020 · Round-2 questionnaires are allowed
- Status: active
- Who decided: Blaine (answered)
- Blaine's words: "Yes" (v2 answers [rounds])
- Where in the code: SKILL.md Phase 2 step 6.

## D-021 · No fixed number of questions
- Status: active
- Who decided: Blaine (answered, Important)
- Blaine's words: "no arbitrary minimum or limit, just whatever it takes. I can't imagine most things would require more than 20-30 questions … book easily has at least 40 sections, but i'd happily answer all" (v2 answers [length])
- What it means: Typically 20–30. Item-by-item tasks can go higher. Quick mode (D-015) keeps big ones manageable.
- Where in the code: SKILL.md step 3.

## D-022 · Keyboard details Blaine didn't specify
- Status: active
- Who decided: AI (assumed, never asked)
- What it means: In the Matters step, Q W E set Sure / Roughly / Guessing, Z X C set the Remember flags, and R opens a note. Shift+Space goes back. Esc leaves a text box (needed, because the letter keys type text while you're in one). Up to 9 options plus "Other".
- Why: These extend Blaine's left-hand layout to the controls added in v2.
- Where in the code: `CONFS`, `MEMS`, the `keydown` handler.

## D-023 · Quick mode is the starting mode when a questionnaire has extras
- Status: active
- Who decided: AI (assumed, never asked)
- Why: Blaine asked for it to "go faster unless I determine I'm willing". Switching to Full is one click.
- Where in the code: `start()` sets `full`.

## D-024 · "How sure am I" and "how well the options fit" are one control
- Status: active
- Who decided: AI (assumed, never asked)
- Blaine's words: "maybe a slider/options that allow me to say how close the given answers match what i'd say … or even ask me follow up questions if an answer that was load bearing wasn't confidently matched" (v2 answers, Anything else)
- What it means: Blaine asked for this and for the confidence toggle (D-008) separately. They're merged into one Sure / Roughly / Guessing control to keep clicks down. The AI follows up on Roughly or Guessing answers with weight ≥ 2.
- Where in the code: `CONFS`; the export instructions; SKILL.md Phase 2 step 3.
