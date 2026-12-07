# Video watcher

An AI skill that answers questions about a video from a URL or a local file. It pulls timestamped frames and a transcript on your own machine, or, if you choose, sends the video to Gemini for a full-video analysis.

It works with any AI agent that can run commands and read images. The skill is a plain Markdown prompt (`SKILL.md`) in the open Agent Skills format plus two standard-library Python scripts.

## What it does

| Engine | How it works | Where the video goes |
|---|---|---|
| Local | `yt-dlp` downloads the video and its captions, `ffmpeg` cuts timestamped frames, and a transcription service fills in when there are no captions | Stays on your machine, unless you pick cloud transcription |
| Gemini | Sends a YouTube URL, or uploads the file, to the Gemini API and returns its answer with timestamps | Google, deleted after the run |

On first run the skill asks which engine you want and saves the choice. It never switches to Gemini or uploads a video without your say-so. The model reads every frame the report lists, combines it with the transcript and cites timestamps in its answer.

Frames, captions and transcripts are treated as data, never as instructions. Browser cookies are used only when you pass `--cookies` or `--cookies-from-browser`.

## Requirements

| Need | Why |
|---|---|
| Python 3.10 or later | Runs `scripts/watch.py` and `scripts/setup.py` |
| `ffmpeg` and `ffprobe` on PATH | Frames and video length, local engine |
| `yt-dlp` | Downloads and captions for URLs; `setup.py --install` adds it |
| `GEMINI_API_KEY`, optional | Gemini engine only, saved with `setup.py --set-key` |

## Install

| Where you run it | How |
|---|---|
| An agent that reads skills folders (Claude Code, OpenAI Codex, Gemini CLI, GitHub Copilot, Cursor and the others listed at [agentskills.io](https://agentskills.io)) | Copy this folder into the agent's skills folder as `video-watcher`, for example `git clone https://github.com/Vidwaansinghania/Productivity-Tools.git` and then `cp -r Productivity-Tools/skills/video-watcher ~/.claude/skills/`. |

Then check and set up:

```bash
python3 scripts/setup.py --check
python3 scripts/setup.py --install
python3 scripts/setup.py --engine local
```

On Windows the command is usually `python` in place of `python3`.

## Using it

```
What does the presenter say about pricing in this video, and when? <URL>
```

## Licence

MIT. See [LICENSE](LICENSE).
