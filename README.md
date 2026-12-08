# Productivity Tools

![Terminal demo of timetable-to-ics: three weekly classes become 24 calendar events and the check passes](assets/demo.gif)

<sub>One of the four, [timetable-to-ics](skills/timetable-to-ics), on an invented timetable.</sub>

Four AI skills for the small jobs that eat a week: turning a timetable screenshot into a calendar, a lecture into study notes, a video into answers, and a job posting into a finished application. Each one is a plain Markdown prompt (`SKILL.md`) in the open [Agent Skills](https://agentskills.io) format, two with a Python script, so they work with Claude, Codex, Gemini, Copilot, Cursor or any capable model.

[Skills](#skills) · [Install](#install) · [Layout](#layout) · [Licence](#licence)

## Skills

| Skill | Give it | You get |
|---|---|---|
| [timetable-to-ics](skills/timetable-to-ics) | A timetable as a PDF, screenshot, spreadsheet or pasted text | An `.ics` calendar file, with a script that re-reads it and checks every event against the source before you import it |
| [lecture-notes-builder](skills/lecture-notes-builder) | A lecture transcript and the slides | One exam-ready note, filed in the course folder of your Obsidian vault: takeaways, notes in slide order with what was said in class, definitions and likely exam points |
| [video-watcher](skills/video-watcher) | A video URL or file and a question | An answer with timestamps, from frames and a transcript cut on your machine, or from Gemini if you choose |
| [co-op-application](skills/co-op-application) | A company, a role and the posting | A tailored one-page resume, a cover letter in the format of one you've sent, a saved posting and a tracker row. It never submits anything |

### Timetable to calendar, in short

```
Turn this timetable screenshot into a calendar. Term runs 7 Jan to 17 Apr, reading week is 16 to 20 Feb.
```

The model reads the image into a JSON spec and shows you a table to confirm. Then `scripts/build_ics.py` writes one event per class in UTC, with the right daylight-saving offset for each date, re-parses the file and prints `RESULT: PASS` or `FAIL`. Import it into a separate calendar so a later version can replace it cleanly.

## Install

| Where you run it | How |
|---|---|
| An agent that reads skills folders (Claude Code, OpenAI Codex, Gemini CLI, GitHub Copilot, Cursor and the others at [agentskills.io](https://agentskills.io)) | Copy the skill folders you want into the agent's skills folder |
| A chat assistant without skills | Paste a skill's `SKILL.md`, below the `---` header, into the first message with your files attached |

With Claude Code as the example:

```bash
git clone https://github.com/Vidwaansinghania/Productivity-Tools.git
cp -r Productivity-Tools/skills/timetable-to-ics ~/.claude/skills/   # one skill
cp -r Productivity-Tools/skills/* ~/.claude/skills/                  # all four
```

Each skill's README lists what it needs: Python 3.9+ for the timetable script, `ffmpeg` and `yt-dlp` for the video watcher, and a `setup.md` to fill in for the application builder.

## Layout

```
skills/
├── timetable-to-ics/        SKILL.md, scripts/build_ics.py
├── lecture-notes-builder/   SKILL.md
├── video-watcher/           SKILL.md, scripts/watch.py, scripts/setup.py, MIT licence
└── co-op-application/       SKILL.md, setup.md
```

These skills used to live in separate repos (Timetable-to-ICS, Lecture-Notes-Builder and Video-Watcher). Those are archived and point here.

## More

| Repo | What it is |
|---|---|
| [Internship-Scraper](https://github.com/Vidwaansinghania/Internship-Scraper) | Searches LinkedIn and Indeed for internship and co-op postings and exports them to Excel. Pairs well with `co-op-application` |
| [Freetools.io](https://github.com/Vidwaansinghania/Freetools.io) | Free tools for PDFs, images, text and data that run in the browser, with nothing uploaded. [Live site](https://vidwaansinghania.github.io/Freetools.io/) |
| [AI-Skills](https://github.com/Vidwaansinghania/AI-Skills) | Skills for finance, writing and improving a coding agent |
| [Vault-Build-and-Maintenance](https://github.com/Vidwaansinghania/Vault-Build-and-Maintenance) | A starter Obsidian vault for working with an AI agent, and the skills that keep it tidy |

## Licence

Apache-2.0, see [LICENSE](LICENSE). Anyone who uses or builds on this work must keep the [NOTICE](NOTICE) file and credit Vidwaan Singhania. `video-watcher` is MIT, with its own licence in its folder.
