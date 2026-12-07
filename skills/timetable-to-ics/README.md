# Timetable to ICS

An AI skill that turns a class or exam timetable into an .ics calendar file, and doesn't hand it over until a script has checked every event against the source.

It works with any capable AI model. The skill is a plain Markdown prompt (`SKILL.md`) in the open Agent Skills format plus one Python script, so nothing in it is tied to one vendor.

## What it does

The source can be a PDF, a screenshot, a spreadsheet or pasted text. The model reads it into a structured spec and shows you a table to confirm, with any open questions (term dates, week ranges, reading week, timezone) asked in one batch. The bundled script then builds the calendar, re-reads the file it wrote, and prints `RESULT: PASS` or `FAIL`.

Each class occurrence becomes its own event in UTC, with the daylight-saving offset correct for that date, so a clock change mid-term can't move a class by an hour. Overlapping sessions are flagged, since they are usually a typo.

## How it works

| Step | What happens |
|---|---|
| 1. Read | The model extracts every session: course, type, day, start, end, location, week pattern, notes. It reads the footnotes and week keys too. |
| 2. Spec | It writes a JSON spec: term dates, timezone, skipped weeks and dates, and the events. The format is at the top of `scripts/build_ics.py`. |
| 3. Confirm | You check the extraction table. Nothing is generated until you do. |
| 4. Build | `build_ics.py` validates the spec, expands every occurrence, converts to UTC, writes RFC 5545 output, re-parses it and compares it with the spec. Exit code 1 means don't use the file. |
| 5. Sanity check | The model works one count out by hand, checks first and last dates, and looks at any event either side of a clock change. |
| 6. Deliver | The .ics file, a per-class summary (count, first date, last date) and the assumptions made. |

## Requirements

| Need | Why |
|---|---|
| Python 3.9 or later | `scripts/build_ics.py` uses `zoneinfo`, added in 3.9. Standard library only otherwise. |
| `pip install tzdata` on Windows | Windows has no system timezone database, so `zoneinfo` needs this package. macOS and Linux don't. |
| An AI model that can read your timetable (PDF, image or text) | To build the spec |
| An agent that can run commands, optional | To run the script for you. Otherwise you run it yourself, as below. |

## Install

| Where you run it | How |
|---|---|
| An agent that reads skills folders (Claude Code, OpenAI Codex, Gemini CLI, GitHub Copilot, Cursor and the others listed at [agentskills.io](https://agentskills.io)) | Copy this folder into the agent's skills folder as `timetable-to-ics`, for example `git clone https://github.com/Vidwaansinghania/Productivity-Tools.git` and then `cp -r Productivity-Tools/skills/timetable-to-ics ~/.claude/skills/`. Each agent documents its own folder. |
| A chat assistant without skills (ChatGPT, Gemini, Claude.ai, a local model) | Paste everything in `SKILL.md` below the `---` header into custom instructions or the first message, attach the timetable, and ask it for the JSON spec. Save the spec as `spec.json` and run the script yourself. |

## Using it

```
Turn this timetable into a calendar. Term runs 28 Sep to 11 Dec, reading week is week 6.
```

Running the script on a spec directly:

```bash
python3 scripts/build_ics.py spec.json term1.ics
```

On Windows the command is usually `python` or `py` in place of `python3`.

Import the file into a new, separate calendar so a later version can replace it cleanly if the timetable changes.

## Licence

Apache-2.0, like the rest of this repo. See [LICENSE](../../LICENSE). Anyone who uses or builds on this work must keep the [NOTICE](../../NOTICE) file and credit Vidwaan Singhania.
