---
name: fal-ai-video-generation
description: Front door of the AI video pack. Connects the video providers (fal through the genmedia CLI or FAL_KEY, Pika through PIKA_API_KEY, Higgsfield through its CLI), says which model fits the job (Seedance 2.6/2.5 for cinematic and product shots, Happy Wan for talking scenes and long takes, Kling 4.5 for first-to-last frame and anime), installs the model skills the user picks, and can make a clip itself with a shared runner that shows the price first, offers a cheap draft and never submits a job twice. Use when the user wants to make an AI video and hasn't picked a model, asks which video model or provider to use, wants to set up or check fal, Pika or Higgsfield for video, wants to install the video skills, or says "make a video", "animate this image", "image to video".
allowed-tools: Bash, Read, Write, Glob
---

# AI video pack: setup, model choice, runner

This folder (`$HOME/.claude/skills/fal-ai-video-generation`, call it `$V`) holds:
- `setup.mjs`: checks and installs the provider CLIs and keys and says the next step.
- `video.mjs`: the shared runner (`models`, `price`, `run`, `status`, `finalize`) for every model on every provider.
- `references/providers.md`: endpoints, field names, prices and CLI commands.

The prompting know-how lives in one skill per model. Members install only the ones they use:

| Skill | Folder | Repo |
|---|---|---|
| Seedance 2.6 / 2.5 | `~/.claude/skills/seedance` | https://github.com/guyaga/seedance |
| Happy Wan | `~/.claude/skills/happy-wan` | https://github.com/guyaga/happy-wan |
| Kling 4.5 | `~/.claude/skills/kling` | https://github.com/guyaga/kling |
| Storyboard Studio (plan first) | `~/.claude/skills/storyboard-studio` | https://github.com/guyaga/10d10s-bonus-storyboard-studio |

## 1. Connect a provider
Run `node $V/setup.mjs`. Show what it prints. If nothing is connected, help with **one** provider, CLI first:
- **fal**: install genmedia (Windows PowerShell `irm https://genmedia.sh/install.ps1 | iex`, Mac/Linux `curl -fsSL https://genmedia.sh/install | sh`), then the user runs `genmedia setup` and pastes a key from https://fal.ai/dashboard/keys. A plain `FAL_KEY=` in `$V/.env` also works.
- **Pika**: no CLI. Key from https://dev.pika.art/keys as `PIKA_API_KEY=` in `$V/.env`. Cheapest for Seedance (about half of fal).
- **Higgsfield**: `npm i -g @higgsfield/cli`, then the user runs `higgsfield auth login` in their own terminal (a browser opens). Fallback `HF_API_KEY=id:secret`.
`node $V/setup.mjs --install` installs the missing CLIs. Never print, echo or commit a key. Each model skill reads keys from its own `.env` or the environment; a key set in the environment (or saved by `genmedia setup` / `higgsfield auth login`) works for all of them.

## 2. Which model for what
| The job | Model | Draft first |
|---|---|---|
| Cinematic shot, product, ad, action, camera moves | **Seedance 2.6** | 2.6 Flash 720p, or Seedance 2.5 at 480p |
| Talking scene, dialogue (Hebrew or English written in the prompt), one long take up to 45 s | **Happy Wan** | 480p |
| From a first frame to a last frame; **anime** | **Kling 4.5** | 480p draft, then `finalize` to 1080p |
| Hebrew lip-sync to a recorded voice | the H3 Lip-Sync skill (Happy Wan) | - |

If unsure, ask one question: "Does anyone speak on screen?" Yes: Happy Wan. Anime: Kling. Otherwise Seedance.

## 3. Hand over or run
- If the model's skill is installed (check `~/.claude/skills/<folder>/SKILL.md`), **use that skill**: it writes the prompt the way the model wants.
- If it isn't, offer to install it (step 4). If the user just wants a quick clip, run it here with step 5.

## 4. Install model skills
Ask which models they want (several are fine). For each: `git clone <repo> ~/.claude/skills/<folder>` (or `git pull` in that folder if it exists), then `node ~/.claude/skills/<folder>/setup.mjs`.

## 5. Running a clip here
1. Start from a picture the user approved when you can (their file, or one made with `nano-banano-pro` or `gpt2-image`). `--start` first frame, `--end` last frame, `--ref` (repeat) references. Frames and references can't be mixed.
2. Prompt: with a first frame, describe only what moves, the camera and the sound. Time ranges for anything longer than a few seconds. Sound on its own line. Length, size and shape go in the flags. Save to `<project>/prompts/<name>.txt`.
3. `node $V/video.mjs price --model M --duration D --resolution R [--start img] [--aspect 9:16]`: tell the user the price on each provider, the recommended (cheapest connected) one, and the draft option. **Wait for a clear yes.**
4. `node $V/video.mjs run ...same flags... --prompt-file f --name shot1 --out <project>/clips --yes`. Without `--yes` it only prints the price (exit 2).
5. If a wait ends or the session breaks: `node $V/video.mjs status --out <project>/clips`. It only checks and downloads. **Never run `run` again to check a job**: a name already in `jobs.json` is refused, so nothing is paid twice. A new take gets a new name.
6. Check: `ffprobe -v error -show_entries format=duration:stream=width,height -of compact clip.mp4` and one frame sheet `ffmpeg -v error -i clip.mp4 -vf "fps=2,scale=480:-1,tile=4x3" -frames:v 1 sheet.jpg`. Look at it, report faults with their second, report the cost.

## Voice and narration
Any voice that goes into a clip is checked before the paid render (the shared Sparta voice check in `scripts/voicecheck/`). It is the same check in every Sparta skill that speaks (`scripts/voicecheck/`, details in `VOICE-CHECK.md` there; it runs the `ai-voice-audio` copy when that one is newer). It listens back (ElevenLabs Scribe v3, or Gemini with only `GEMINI_API_KEY`), shows a table `line | wrote | heard | problem | fix`, retakes only the failing lines (2 rounds at most), and saves the spelling that fixed a word to `~/.voice-check/pronunciation.json`, so it comes out right next time. Rows marked (listen) pass but need one listen (two readings, stress). Add a spelling by hand with `vc.mjs say "word=spelling"`; keep a flagged take the user listened to with `vc.mjs accept --audio <file>`. Not Hebrew: `--lang en` still catches wrong, missing and extra words. Cost: under $0.01 for a 45 s film.
- A voice track or narration from a voice skill: that skill runs the check. To check one here: `node ~/.claude/skills/fal-ai-video-generation/scripts/voicecheck/vc.mjs check --script line.txt --audio line.wav`, then `vc.mjs gate --audio line.wav` must say GO before the render.
- Lines the video model voices itself (Happy Wan dialogue in the prompt) can't be checked before: after the 480p draft, `ffmpeg -i clip.mp4 -vn draft.wav` and check `draft.wav` against the lines before paying for the final.

## From a storyboard
`storyboard-studio` writes `<project>/handoff.json` after its second approval: one entry per scene with model, seconds, resolution, aspect, start image, references and prompt file. Hand each scene to the installed skill for its model (or run it here): price every scene, show the total, get one yes for the total, render the first scene alone, then the rest.
- After scene 1 passes, submit the rest one after another with `--wait 0` (each run sends the job and returns), then collect them all with one `status --out <project>/clips`. All model skills share the same runner and `jobs.json`, so one `status` collects every model.
- A shot that fails the check gets a new name (`s6b`) and a changed prompt; never trim a glitch away.

## Troubleshooting
| Problem | Fix |
|---|---|
| "not connected" | `node $V/setup.mjs`, follow its next step |
| Higgsfield "No workspace selected" | `higgsfield workspace list`, then `higgsfield workspace set <id>` |
| "already submitted" | `node $V/video.mjs status --out <dir>` |
| `genmedia` not found after install | open a new terminal |
| Price "unknown" | check `genmedia pricing <endpoint>` or the provider's page and tell the user before running |

- **Choosing a camera move, lighting or transition?** Use the cinematic-shots skill (`node scripts/shots.mjs pick <feeling> --model <m>`, https://github.com/guyaga/cinematic-shots); every phrase says whether it worked on Seedance, Kling or Happy Wan.

Part of Sparta by Guyaga (https://guyaga.club). If you copy or adapt this skill, keep this credit.
