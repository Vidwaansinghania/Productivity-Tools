# Co-op application

An AI skill that builds the paperwork for one co-op, internship or job application: a tailored one-page resume, a cover letter in the exact format of one you've already sent, an optional course list and a saved copy of the posting. It never submits anything.

It works with any capable AI model that can edit Word files and export PDFs. The skill is a plain Markdown prompt (`SKILL.md`) in the open Agent Skills format, plus a `setup.md` you fill in once.

## What it does

You name a company and a role. The model reads the posting, makes a folder for the application, tailors a copy of your master resume to one page, and writes a cover letter that copies the font, margins, header and spacing of a reference letter. It renders every PDF to an image to check the layout and page count, updates your tracker row, and hands you the list of files.

## Rules it follows

| Rule | Why |
|---|---|
| Nothing is submitted, sent or uploaded | You stay the one who applies |
| "Applied" is recorded only from your word or a confirmation email | A finished PDF doesn't mean it went in |
| Submitted folders are frozen | What you sent stays as you sent it |
| No negatives about you in any document | A missing skill gets the closest thing you've used instead |
| No claims the master resume doesn't support | Every line has to be true |

## Requirements

| Need | Why |
|---|---|
| A master resume as .docx | Every tailored version starts from it |
| An agent that can edit .docx and export PDF | Claude Code, Codex and similar agents can, with Word or LibreOffice installed |
| A sent cover letter to copy, optional | Gives the letter its format |
| A tracker spreadsheet, optional | One row per application |

## Install

| Where you run it | How |
|---|---|
| An agent that reads skills folders (Claude Code, OpenAI Codex, Gemini CLI, GitHub Copilot, Cursor and the others listed at [agentskills.io](https://agentskills.io)) | Copy this folder into the agent's skills folder as `co-op-application`, for example `git clone https://github.com/Vidwaansinghania/Productivity-Tools.git` and then `cp -r Productivity-Tools/skills/co-op-application ~/.claude/skills/`. Then fill in `setup.md`, or let the skill ask you on first run. |
| A chat assistant without skills | Paste `SKILL.md` below the `---` header into the first message with your resume, the posting and a reference letter attached. You save the files yourself. |

## Using it

```
Build an application for Northwind Bank, Risk Analyst co-op. Posting: <link>
```

## Licence

Apache-2.0, like the rest of this repo. See [LICENSE](../../LICENSE). Anyone who uses or builds on this work must keep the [NOTICE](../../NOTICE) file and credit Vidwaan Singhania.
