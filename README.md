# intake

A skill for Claude Code and GitHub Copilot that interviews you before a project
starts. The AI writes a clickable questionnaire, you answer it in your browser and
paste the summary back, and every decision gets logged in plain English and linked
to the code.

## Install

**With Git** (you can update later with `git pull`):

Windows:
```
git clone https://github.com/blainemauri/intake-skill %USERPROFILE%\.claude\skills\intake
```
Mac/Linux:
```
git clone https://github.com/blainemauri/intake-skill ~/.claude/skills/intake
```

**Without Git:** Code → Download ZIP, unzip it, rename the folder to `intake`, and
put it in `.claude/skills/` in your home folder.

## Use

Type `/intake` followed by a description of what you want. See `SKILL.md` for how it
works and `DECISIONS.md` for why it works that way.
