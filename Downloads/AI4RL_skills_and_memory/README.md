# Animation - AI for Real Life

Everything needed for any Claude account to make **AI for Real Life** Instagram Reels exactly like reels 01-09: the skill, the house style, the scripts, every finished film's source, the fonts, the SFX library, the original uploads, and the memory about how Sathya works.

## Set up a new Claude account (5 minutes)

1. **Install the skill**: claude.ai -> Settings -> Capabilities -> Skills -> Upload skill -> `dist/ai4rl-motion-reel.zip`.
   Optional: upload the other zips in `dist/` (Sathya's other skills: finance-reel-master, echelon-preamble-mograph, kinetic-collage-typography, cinedance, ...).
2. **Load the memory**: follow `memory/HOW-TO-IMPORT.md` (paste, or add as Project knowledge).
3. **Check the Motion artifact type exists** in that account (in Cowork / Claude with artifacts, ask: "list the artifact types"). Reels are Motion films.
4. Start a reel: attach the script + VO and say *"New AI for Real Life reel - use the ai4rl-motion-reel skill. Assets are in the GitHub repo Animation-AI4RealLife."* Attach `library/fonts/*`, `library/brand/*` (and `library/sfx/*.wav` for the mix) if the session can't read the repo.

## What's where

| Folder | Contents |
|---|---|
| `skills/ai4rl-motion-reel/` | **The skill**: `SKILL.md`, `references/` (style guide, film architecture + UI API, rules & gotchas, sound, workflow, reels catalog), `scripts/` (VO timing, GIF sticker cutter, zone audit, score test, push builder, SFX mix), `template/modules/` (starter `base.css`, `shared.js`, brand end card) |
| `skills/user-skills/` | Sathya's other Claude skills (source) |
| `dist/` | Ready-to-upload skill zips |
| `reels/NN-*/film/` | Exact source of every finished film: `modules/` (scenes.json, scene-*.js, shared.js, base.css, score.js) + `assets/` (sprites, fonts, logo, paper) |
| `reels/NN-*/vo/`, `build/` | Voice-over used, per-reel sticker cutter + SFX mix scripts + sprite sizes |
| `library/fonts/` | Allenoire-400, Morven-400, Regarn-100/400/700/900 (woff2) |
| `library/brand/` | `logo.webp` (AI for Real Life end card), `paper2.webp` (paper wall) |
| `library/stickers/` | stickers reused across reels (hand stamp, computer) |
| `library/sfx/` | Sathya's SFX library as WAV (used by the mix scripts) |
| `source-uploads/` | Original uploads: font TTFs, SFX MP3s, ElevenLabs voice-overs, sticker sheets (GIF/PNG) and reference images |
| `memory/` | What Claude knows about Sathya and these reels |

## Live films

| # | Reel | Film |
|---|---|---|
| 01 | Never Give an AI Your Bank Password | https://claude.ai/artifact/77L1qUr13NsdPx8kVCW48U |
| 02 | The $6.3B Laptop | https://claude.ai/artifact/1cXnb2QqFUb679BLC2p9j6 |
| 03 | The Robot Race | https://claude.ai/artifact/D4Zbq6FjC6pCoqz3vMmsqx |
| 04 | The AI Money Loop | https://claude.ai/artifact/9j1vga8hFTc8ee2oFLBMDj |
| 05 | The Harvard AI Warning | https://claude.ai/artifact/PhzvfMYQUm44V2kG7D7FRv |
| 06 | How Sam Altman Bent Reality | https://claude.ai/artifact/8wurd8jXFKi6K7m2i3GPLW |
| 07 | Clone Yourself with AI | https://claude.ai/artifact/AtFLYkveAAKSxBrByfZfQh |
| 08 | Pick the Right Claude Model | https://claude.ai/artifact/7qKYEVd7nrNd42zXdB5koS |
| 09 | Adobe MAX: 3 Changes That Matter | https://claude.ai/artifact/GqKF8nC5yTwnGjvHUooxUC |

These links open only for Sathya's account unless shared from the film's Share menu. To rebuild a film in another account, create a new Motion film and push `reels/NN-*/film/` with `skills/ai4rl-motion-reel/scripts/build_push.py` (see `references/film-architecture.md`).

## Not included

- Stock video clips (Envato / Pexels downloads) and the third-party launch video - licensed footage, re-download from the source if needed.
- The Motion type's own files (its offline renderer `render.mjs` and reference pages) - they come with the Motion type in any account.

## Keep this repo private

It contains licensed fonts (Allenoire, Morven, Regarn), the SFX library and voice-overs.
