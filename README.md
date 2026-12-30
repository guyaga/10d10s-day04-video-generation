<p align="center">
  <img src="cover.jpg" alt="AI Video Generation" width="100%">
</p>

# AI Video Generation

The front door of the video pack. One setup for the video providers, a short "which model for what" guide, and an install prompt that adds only the model skills you want.

## At a glance

- **What it makes:** MP4 video clips of 2-45 seconds with sound, from a text prompt or your own pictures (first frame, last frame, reference images), saved to your project's `clips` folder.
- **Good for:** animating a product photo into a short ad; a Hebrew talking scene with lip-sync; moving between a first and a last frame; picking the right video model and the cheapest provider you have.
- **Models and tools:** Seedance 2.6 and 2.5, Happy Wan and Kling 4.5, through fal (`genmedia` CLI), Pika or Higgsfield (`higgsfield` CLI). You need one provider; the others are optional. Optional: ffmpeg for checking clips.
- **What you need:** Node.js 18+ and an account with credit on one provider. fal: `irm https://genmedia.sh/install.ps1 | iex` (Windows) or `curl -fsSL https://genmedia.sh/install | sh` (Mac/Linux), then `genmedia setup`. Higgsfield: `npm i -g @higgsfield/cli`, then `higgsfield auth login`. Pika has no CLI: `PIKA_API_KEY` in `.env`. Key fallback: `FAL_KEY` or `HF_API_KEY`. `node setup.mjs` shows what is connected. It does not run without a provider.
- **Cost:** about $0.33-0.45 for a 5-8 second draft, $1.30 (Pika) or $2.55 (fal) for 5 s of Seedance 2.6 at 720p, $3.00 for 30 s of Happy Wan at 720p. The live price is shown and waits for your yes before anything is paid.
- **Time:** a few minutes per clip (estimate).
- **Works with:** seedance, happy-wan, kling, storyboard-studio, nano-banano-pro, gpt2-image, ai-video-analyzer, ai-video-editor, ai-voice-audio.
- **Voice check:** before a voice goes into a paid clip, the voice is heard back and compared with the script (the shared Sparta voice check): a table of written / heard / fix, retakes of only the failing lines, and fixes saved to your pronunciation list for next time. Uses your ElevenLabs key (Scribe) or your Gemini key, under $0.01 a film.
- **Install:** Members: copy the install prompt from the skill's page at guyaga.club. Or by hand: `git clone https://github.com/guyaga/10d10s-day04-video-generation ~/.claude/skills/fal-ai-video-generation`

## What it makes
- Video clips of 2-45 seconds with sound, from a text prompt or your own pictures (first frame, last frame, reference images).
- It connects **fal**, **Pika** or **Higgsfield**, tells you which model fits the job, and installs the model skills you pick:

| Model skill | Best for |
|---|---|
| [Seedance](https://github.com/guyaga/seedance) (2.6 / 2.5) | cinematic shots, products, ads, action, camera moves |
| [Happy Wan](https://github.com/guyaga/happy-wan) | talking scenes, dialogue, one long take up to 45 s |
| [Kling 4.5](https://github.com/guyaga/kling) | first frame to last frame, anime |
| [Storyboard Studio](https://github.com/guyaga/10d10s-bonus-storyboard-studio) | plan the scenes and approve them before any video |

- Every route **shows the price and waits for your yes**, offers a cheap draft (480p or Flash) before the final, picks the cheapest provider you have connected, and never pays twice for the same job.

## What you need
- **Claude Code** and **Node.js 18+**. ffmpeg is optional (for checking clips).
- **One** of these accounts, with credit:

| Provider | How you connect | Good for |
|---|---|---|
| **fal** | `genmedia` CLI (official) + a key from [fal.ai/dashboard/keys](https://fal.ai/dashboard/keys) | every model, easy start |
| **Pika** | API key from [dev.pika.art/keys](https://dev.pika.art/keys) (no CLI exists) | **cheapest for Seedance** (about half of fal) |
| **Higgsfield** | `higgsfield` CLI with browser login | if you already pay for Higgsfield credits |

**What it costs** (list prices, December 2026; the skill always shows the live price first):

| Clip | Approx. cost |
|---|---|
| Happy Wan, 8 s at 480p (draft) | $0.40 |
| Kling 4.5, 5 s at 480p (draft) | $0.33 |
| Seedance 2.6 Flash, 5 s at 720p, on Pika | $0.45 |
| Seedance 2.6, 5 s at 720p, on Pika / on fal | $1.30 / $2.55 |
| Happy Wan, 30 s at 720p | $3.00 |

Start with $5-10 of credit.

## Install
Paste this into Claude Code:

```
Install the AI video pack. First clone https://github.com/guyaga/10d10s-day04-video-generation into ~/.claude/skills/fal-ai-video-generation (if the folder exists, run git pull there instead) and run node ~/.claude/skills/fal-ai-video-generation/setup.mjs. Then ask me which model skills I want - Seedance (https://github.com/guyaga/seedance into ~/.claude/skills/seedance), Happy Wan (https://github.com/guyaga/happy-wan into ~/.claude/skills/happy-wan), Kling 4.5 (https://github.com/guyaga/kling into ~/.claude/skills/kling), Storyboard Studio (https://github.com/guyaga/10d10s-bonus-storyboard-studio into ~/.claude/skills/storyboard-studio) - install only those, and walk me through connecting one provider.
```

`setup.mjs` checks what is installed and connected and tells you the next step in plain words. `node setup.mjs --install` installs the missing CLIs for you.

**Connect fal (recommended start):**
1. Windows PowerShell: `irm https://genmedia.sh/install.ps1 | iex` · Mac/Linux: `curl -fsSL https://genmedia.sh/install | sh`
2. Make a key at [fal.ai/dashboard/keys](https://fal.ai/dashboard/keys) and add credit.
3. Run `genmedia setup` in your terminal and paste the key.

**Connect Pika:** make a key at [dev.pika.art/keys](https://dev.pika.art/keys), add credit, and put `PIKA_API_KEY=...` in `~/.claude/skills/fal-ai-video-generation/.env` (copy `.env.example`).

**Connect Higgsfield:** `npm i -g @higgsfield/cli`, then `higgsfield auth login` (a browser opens). If it later says "No workspace selected", run `higgsfield workspace list` and `higgsfield workspace set <id>`.

**Prefer a plain key over a CLI?** Put `FAL_KEY=...` (fal) or `HF_API_KEY=id:secret` (Higgsfield) in the same `.env` file. The skill uses the CLI when it is there and the key when it isn't.

> Installed the old version with the fal MCP? It still works for other things. This skill no longer needs it; run the install prompt above to update.

## First requests to try
- "Animate this photo into a 5-second video: the steam rises from the cup and the camera slowly pushes in." (attach or point to a picture)
- "Make a 10-second Hebrew talking scene: a barista tells a customer the coffee machine is broken. Cheap draft first."
- "Here are a first frame and a last frame. Make a 6-second Kling video that moves between them."
- "Make me a product shot of my sneaker for Instagram Reels, 9:16, with Seedance. What will it cost on each provider?"
- "Check my video jobs" (picks up anything still running, never pays again)

Works well with `nano-banano-pro` and `gpt2-image` (make the first frame), `ai-video-analyzer` (check the clip) and `ai-video-editor` (cut and add sound).

## What's inside
| File | What it does |
|---|---|
| `SKILL.md` | Which model for what, provider setup, installing model skills, running a quick clip |
| `setup.mjs` | Checks and installs the CLIs and keys; reports what is connected |
| `video.mjs` | Shared runner: `price`, `run`, `status`, `finalize` on fal, Pika and Higgsfield (each model skill ships a copy) |
| `references/providers.md` | Endpoints, field names, prices and CLI commands |

## Troubleshooting
| Problem | Fix |
|---|---|
| "Nothing is connected yet" | Follow the next step `setup.mjs` prints; you need only one provider |
| `genmedia` not found right after installing | Open a new terminal (the installer adds it to PATH) |
| Higgsfield "No workspace selected" | `higgsfield workspace list`, then `higgsfield workspace set <id>` |
| "already submitted" | Ask Claude to check the jobs; it runs `status`, which never pays again |
| Insufficient credit | Add credit on the provider's site |

---

Made by Guy Aga for **Sparta by Guyaga**, the Hebrew-first AI club at https://guyaga.club. Members get the step-by-step video for this skill, the courses, hourly AI news and the community.
