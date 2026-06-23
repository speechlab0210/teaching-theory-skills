---
name: video-production
description: "AI educational video production pipeline. Use when producing lecture videos, tutorial videos, or educational content. Covers script writing, HTML slides, slide screenshots, TTS narration (ElevenLabs), ASR verification, and FFmpeg video assembly."
---

# Video Production Skill

End-to-end pipeline for producing AI-narrated educational videos with slides.

## Quick Start

```
1. Create project directory and cd into it
2. Write narration.json (script)
3. Create HTML slides in slides/
4. Screenshot slides → PNG
5. TTS narration → MP3 (with ASR verification)
6. FFmpeg assemble → video.mp4
7. (Optional) Whisper subtitles → video_sub.mp4
8. Quality check
```

## Configuration

Create `config.json` in your project directory (or use env vars):

```json
{
  "tts": {
    "provider": "elevenlabs",
    "voiceId": "YOUR_VOICE_ID",
    "model": "eleven_multilingual_v2"
  },
  "asr": {
    "provider": "openai",
    "model": "whisper-1",
    "language": "zh",
    "passThreshold": 0.85
  },
  "video": {
    "width": 1920,
    "height": 1080,
    "audioBitrate": "192k",
    "slidePadding": 1.0
  },
  "branding": {
    "watermark": "Your Channel",
    "fontFamily": "'Microsoft JhengHei', 'Noto Sans TC', sans-serif"
  },
  "ffmpeg": "ffmpeg",
  "ffprobe": "ffprobe"
}
```

**Environment variables** (required):
- `ELEVENLABS_API_KEY` — ElevenLabs TTS
- `OPENAI_API_KEY` — Whisper ASR
- `TTS_VOICE_ID` — your TTS voice id (or set it in `config.tts.voiceId`)

> ⚠️ Never hardcode API keys in scripts or commit them to git.
> If your narration uses a cloned or custom voice, make sure you have permission to use it.

---

## Checklist (mandatory, do not skip steps)

```
□ 1. Write narration.json
□ 1.5 ⭐ ALIGNMENT CHECK: Count narration entries and slide count — they MUST be equal!
     narration.json has N entries → you MUST have exactly N slides.
     If narration splits a topic across 2 entries, there must be 2 separate slides.
     If one slide covers multiple points, the narration must be ONE entry.
     Mismatch = audio/visual desync in final video!
□ 2. Create HTML slides
□ 3. Screenshot slides → PNG
□ 4. ⭐ Visual check: image tool on screenshots (font size, layout, mobile-readable?)
□ 5. TTS synthesis
□ 6. ⭐ ASR verification (similarity ≥ 0.85, must not skip)
□ 7. FFmpeg assemble → video.mp4
□ 8. ⭐ Quality check: ffprobe audio bitrate + screenshot from video + visual verify
□ 9. (Optional) Whisper subtitles → SRT → burn in → video_sub.mp4
□ 10. ⭐ Generate a cover/thumbnail → thumbnail.jpg (1280×720, ≤2MB)
□ 11. Upload video to YouTube (start as unlisted)
□ 12. ⭐ Upload thumbnail to YouTube → save → verify preview shows your cover (not default frame)
□ 13. (After review) Set visibility to public
```

**The ⭐ steps are non-negotiable.** Skipping any one has caused entire batches of videos to be wrong.

> 🔴 **Cover is mandatory — not optional.** A documented failure mode: running the whole pipeline through "set public" but skipping the cover, shipping with YouTube's default still frame. Always generate and attach a cover before publishing.

---

## Step 1: Script (`narration.json`)

A JSON array of strings, **one per slide** (CRITICAL: array length MUST equal slide count):

> 🚨 **#1 cause of bad videos: narration/slide count mismatch.**
> If your script has a topic split across 2 narration entries but only 1 slide,
> every slide after that point will play the WRONG audio.
> Always verify: `narration.json entries == number of slide HTML files`

```json
[
  "開場白，吸引注意力...",
  "第一個重點，配合比喻...",
  "第二個重點...",
  "結尾，call to action..."
]
```

### Writing guidelines

- **80–150 characters per slide** (Chinese). Too short = rushed; too long = TTS breaks.
- **Conversational tone**: use metaphors, rhetorical questions, humor.
- **One concept per slide.** Don't cram.
- **Story > Information.** Viewers remember stories, not bullet lists.

### TTS-friendly writing (important!)

TTS engines mispronounce things. Prevent it at the script stage:

| Problem | Fix |
|---------|-----|
| English abbreviations (LLM, NLP) | Spell out or use Chinese equivalent |
| Raw numbers (135,000) | Chinese numerals (十三萬五千) |
| Long sentences (>50 chars) | Split with punctuation |
| Parenthetical content | Rewrite as natural speech |
| Repeated particles (的的, 了了) | Proofread carefully |
| Heteronyms (還/重/長/得…) | Scan with `references/heteronyms.json` |

See `references/narration-style.md` for the detailed style guide (語氣／TTS 寫法).

> 📚 **Teaching constitution = `references/teaching-style.md` (read before every shoot).** It distills the "how to teach so people actually understand" principles: the audience didn't run your experiment, translate abstract metrics into felt 0–100 scores + anchors, gloss every term before using it, use real screenshots not mockups, end on a first-person takeaway, neutral documentary framing, AI disclosure, clear attribution, don't make every video identical, and add a layperson critic in review. Ends with a one-page pre-shoot checklist.

---

## Step 2: Slides (`slides/`)

There are two ways to make slides. Pick per project:

### Option A — Generated full-frame slides (text-to-image model)

Generate each slide as one full-frame image (e.g. a white-background hand-drawn teaching style). Good for a warm, illustrated look; renders Chinese text + numbers reliably.

Standard flow:
1. One Chinese prompt per slide: white background, hand-drawn teaching style (bold black title top-left with underline, thin black arrows, lots of whitespace, a small mascot in the corner, stick figures not real faces, "all Chinese text must be exactly correct"). Wrap on-screen text in 「」 quotes. 1536×1024 / quality high.
2. Batch-generate ≤4–5 parallel lanes (~120s each). **Do NOT run Whisper during generation** (they deadlock each other — see lessons-learned).
3. **Eyeball every slide** (image tool): typos / garbled text / wrong numbers → regenerate that single slide (API errors like 502 also just need a single re-run).
4. Pad each slide for a subtitle band: 1536×1024 → scale 1410×940 → pad to 1920×1080, leaving a 140px white band at the bottom for subtitles (dark text, FontSize 30 / MarginV 30).
5. Generate the cover the same way, 1280×720 using **pad, not crop** (crop cuts off the title).

### Option B — HTML slides

Create one HTML file per slide: `slides/slide_01.html`, `slides/slide_02.html`, etc. Lets you reserve a safe subtitle area and use web fonts.

### Design rules

| Element | Minimum font size | Notes |
|---------|-------------------|-------|
| Main title | **≥72px** | Bold, high contrast |
| Subtitle / section header | ≥36px | |
| Body text / labels | **≥32px** | This is the absolute floor |
| Key numbers / highlights | ≥48px | Go bigger for emphasis |
| Watermark / branding | ≥20px | Only element allowed smaller |
| Secondary text color | ≥ `#bbb` | No dark grays (#666) |

> 🔴 **Never use <24px body text.** It's invisible on mobile. Fewer points in bigger font > more points in tiny font.

### Layout rules

- **Resolution**: match `video.width` × `video.height` (default 1920×1080)
- **Fill 80%+ of the canvas.** No small cards floating in the center.
- Use `display: flex; align-items: center; justify-content: center` for vertical centering.
- Use `padding: 60-80px` instead of `max-width` to fill horizontal space.
- Dark gradient background (e.g., `#1a1a2e → #0f3460`).
- **Every element on the slide must be mentioned in the narration** (and vice versa).

### Template

See `references/slide-template.html` for a ready-to-use base template.

### Two screenshot methods (for HTML slides)

1. **Playwright/Puppeteer** (recommended) — better visual quality, supports web fonts
2. **Node Canvas** (`scripts/generate_slides.js`) — no browser needed, good for simple slides

---

## Step 3: Screenshot Slides

```bash
node scripts/screenshot.js [slides_dir] [slide_count]
```

Or manually with Playwright:

```javascript
const page = await context.newPage();
await page.goto('file:///' + htmlPath);
await page.screenshot({ path: pngPath });
```

**After screenshotting, use an image inspection tool to verify:**
1. Font sizes are readable on mobile
2. Content fills 80%+ of the frame
3. No overflow or clipping
4. Colors have sufficient contrast

---

## Step 4: TTS Narration

```bash
node scripts/tts_with_asr.js [project_dir]
```

The script reads `narration.json` from the project directory, synthesizes each entry via ElevenLabs, and saves to `audio/slide_XX.mp3`.

**Settings** (adjustable in config or script):
- `stability`: 0.5
- `similarity_boost`: 0.75
- Max retries: **5** per slide

---

## Step 5: ASR Verification (mandatory!)

Built into `tts_with_asr.js`. After each TTS synthesis:

1. Transcribe the audio with Whisper
2. Compute character-overlap similarity between original text and transcript
3. **≥ 0.85 = PASS** (important videos targeting ≥ 0.90)
4. < 0.85 = FAIL → adjust wording and retry (up to 5 times)

**Adjustment rules:**
- ✅ Swap synonyms, add spaces, rewrite numbers in Chinese
- ✅ Split long sentences
- ❌ Do not change the meaning
- ❌ Do not remove important information

> 📌 For number-dense narration, Whisper writes Chinese numbers as digits and trips the character-overlap score even when the audio is correct. Add a tone-less pinyin second-gate (see `references/lessons-learned.md`) instead of chasing retries forever.

---

## Step 6: FFmpeg Assembly

```bash
node scripts/assemble.js [project_dir]
```

The script:
1. Pairs each `slides/slide_XX.png` with `audio/slide_XX.mp3`
2. Creates per-slide clips with 1-second padding
3. Concatenates all clips into `video.mp4`

**Key FFmpeg flags:**
- `-b:a 192k` — required, otherwise audio may be silent (2kbps)
- `-tune stillimage` — much smaller file size for slide-based video
- `-pix_fmt yuv420p` — compatibility with all players
- `-shortest` — clip length follows the shorter stream

> 🔴 Splicing slide clips with **external real footage**? The simple concat-copy path produces files that strict players refuse. Use the concat-FILTER re-encode path in `references/lessons-learned.md` ("clips that won't play").

---

## Step 7: Quality Check (three checks, all required)

### 7a. Audio bitrate
```bash
ffprobe -v error -show_entries stream=codec_type,codec_name,bit_rate -of default video.mp4
```
- ✅ ~130–192 kbps AAC
- ❌ ~2 kbps or N/A = TTS failed silently

### 7b. Visual verification
```bash
ffmpeg -ss 3 -i video.mp4 -frames:v 1 -update 1 verify.png
```
Use image tool to compare `verify.png` against `slides/slide_01.png`. Content must match.

### 7c. Font size check
Inspect `verify.png`: are all text elements readable at mobile size?

---

## Step 8: Subtitles (Optional but Recommended)

### Process

> ⚠️ **CRITICAL: Use actual clip durations for offset calculation, NOT `audioDur + padding`!**
> FFmpeg's `-shortest` flag means clip duration ≈ audio duration (the padding is NOT added).
> If you assume `offset += audioDur + 1.0`, subtitles drift +1s per slide (15s late by slide 16).
> Always use `ffprobe` on `temp/clip_XX.mp4` to get the real duration.

1. **Calculate slide offsets from ACTUAL clip files:**
   ```
   for each slide i:
     clipDur = ffprobe("temp/clip_XX.mp4")   // CORRECT: actual clip duration
     offset[i] = cumulativeOffset
     cumulativeOffset += clipDur
   // WRONG: offset += audioDur + PADDING — drifts +1s per slide!
   ```
2. For each slide's audio, send to Whisper with `response_format: verbose_json` for local timestamps
3. Replace Whisper's transcription with original narration text (Whisper Chinese is error-prone)
4. Compute global subtitle time: `globalTime = slideOffset + whisperLocalTime`
5. Break into subtitle segments at natural boundaries (periods, question marks, commas at ≥18 chars)
6. Generate SRT file with BOM (`﻿`) for Windows compatibility
7. Burn subtitles into video with FFmpeg

> 🔴 **For rough / cloned / fine-tuned voices, do NOT use Whisper word timestamps** — they collapse or overrun. Use the silencedetect + character-width method in `references/lessons-learned.md`.

### Subtitle style
```
subtitles='subs.srt':force_style='FontName=Microsoft JhengHei,FontSize=14,PrimaryColour=&H00FFFFFF,OutlineColour=&H00000000,BackColour=&H80000000,Outline=1,Shadow=0,MarginV=6,Alignment=2,BorderStyle=3'
```

- **FontSize=14**: readable without blocking slide content
- **BorderStyle=3**: semi-transparent background box
- **MarginV=6**: near bottom edge

### Output
- `video.mp4` — no subtitles
- `subtitles_aligned.srt` — subtitle file
- `video_sub.mp4` — final version with burned-in subtitles

---

## Output Structure

```
my-video-project/
├── config.json              ← (optional) project config
├── narration.json           ← script text per slide
├── slides/
│   ├── slide_01.html        ← source
│   ├── slide_01.png         ← screenshot
│   ├── slide_02.html
│   ├── slide_02.png
│   └── ...
├── audio/
│   ├── slide_01.mp3
│   ├── slide_02.mp3
│   └── ...
├── temp/                    ← intermediate clips
│   ├── clip_01.mp4
│   └── ...
├── video.mp4                ← final (no subtitles)
├── subtitles_aligned.srt    ← (optional) subtitle file
└── video_sub.mp4            ← (optional) final with subtitles
```

---

## Scripts Reference

All scripts are in the `scripts/` directory of this skill. They work from the **current working directory** (CWD) by default.

| Script | Purpose | Usage |
|--------|---------|-------|
| `screenshot.js` | Playwright HTML→PNG | `node screenshot.js [dir] [count]` |
| `generate_slides.js` | Node Canvas slide generator | Edit slide data in script, then run |
| `tts_with_asr.js` | ElevenLabs TTS + Whisper ASR | `node tts_with_asr.js [dir]` |
| `assemble.js` | FFmpeg video assembly | `node assemble.js [dir]` |

---

## Verified Success Pattern

This exact sequence reliably produces a video with perfectly synced subtitles (drift within ~0.02s):

1. **HTML slides** → Playwright screenshot → 1920×1080 PNG
2. **ElevenLabs TTS** + Whisper ASR verification (≥0.85)
3. **FFmpeg assembly** with `-shortest -tune stillimage -pix_fmt yuv420p -b:a 192k`
4. **Subtitle generation** using ffprobe on actual `temp/clip_XX.mp4` files for offset calculation
5. **Whisper verbose_json** for per-segment speech timestamps within each slide
6. **SRT burn-in** with `subtitles=subs.srt:force_style='FontName=Microsoft JhengHei,FontSize=14,...'`
7. **YouTube upload** via a pre-authenticated browser session → set PUBLIC after review

### Lessons from subtitle sync (critical, cost 2+ hours to debug)

1. **Root cause**: `offset += audioDur + padding` is WRONG because FFmpeg's `-shortest` truncates the padding. Actual clip duration ≈ audioDur, NOT audioDur + 1.0s.
2. **Symptom**: Subtitles drift +1s per slide. By slide 16, they're ~16s late.
3. **Detection**: Compare ffprobe duration of `temp/clip_XX.mp4` vs assumed `audioDur + 1.0`. Every clip showed exactly -1.000s difference.
4. **Fix**: Always use `ffprobe -v error -show_entries format=duration -of csv=p=0 temp/clip_XX.mp4` for offset calculation.
5. **Verification**: Log total accumulated offset vs actual video duration at the end. They should match within 0.1s.

### Thumbnail creation pattern

> **🎯 Generate the cover with a text-to-image model** that renders Chinese text well, rather than hand-coding HTML. Faster and better-looking, and Chinese text rendering is production-ready.

**Standard prompt template:**
```
Design a YouTube thumbnail, 16:9 landscape. Main title in large bold Chinese reading 『<TITLE>』,
<font/color description>. Background <style description>. Put <icon/character> on the <left/right>.
Overall style <channel tone>, eye-catching, suitable for an educational channel cover.
```

**Steps:**
1. Open your image-generation tool of choice.
2. Type the Chinese prompt and submit.
3. Wait ~30–90s (Chinese covers ~30s; complex scenes 1–2 min).
4. Download → rename to `thumbnail.png`.

**Prompt note:** with mixed Chinese/English + full-width brackets + many symbols, the input box may swallow the English. Pure Chinese is most reliable; isolate required English with single quotes (e.g. `『ChatGPT 新模型』`). Use **pad, not crop**, when fitting a 1536×1024 generation into 1280×720 (crop cuts off the title).

An HTML+Playwright thumbnail flow is kept only as a fallback (for when the image API is down).

---

## Troubleshooting

See `references/lessons-learned.md` for a comprehensive list of past issues and fixes, including:
- Path bugs (`__dirname` vs CWD)
- Silent audio (missing `-b:a`)
- Wrong slides in final video (path mismatch)
- Font too small for mobile
- Empty whitespace in slides
- TTS pronunciation failures
- Subtitle drift from the `-shortest` flag
- Mixing two TTS providers (resample first)
- Mixed-source clips that "won't play" in strict players
- Subtitle alignment for rough / cloned voices (silencedetect method)

### 🔴 Mixing TTS providers? Resample first

When a single video uses **two different TTS providers** (e.g. a cloud API for the main narrator + a different engine for a second character's voice), their default sample rates DIFFER:

| Provider | Default sample rate |
|---|---|
| ElevenLabs `eleven_multilingual_v2` mp3 | 44100 Hz |
| OpenAI `tts-1` / `tts-1-hd` mp3 | 24000 Hz |
| Some self-hosted engines | 32000 Hz |

If you concat clips with mismatched sample rates, ffmpeg won't error but **some players (Windows built-in player, certain web players) will choke at the transition point** — the user reports "the video won't play from a certain point." VLC usually plays through but with a glitch.

**Fix**: Resample the off-rate mp3 BEFORE running `assemble.js`:

```bash
ffmpeg -y -i audio/slide_14.mp3 -ar 44100 -ac 1 -b:a 160k audio/slide_14_44k.mp3
mv audio/slide_14_44k.mp3 audio/slide_14.mp3
```

Then run `assemble.js`. Verify uniform sample rate across all clips:

```bash
for c in temp/clip_*.mp4; do
  ffprobe -v error -select_streams a -show_entries stream=sample_rate -of default=nk=1:nw=1 "$c"
done
# all should print 44100
```

**Detection**: if a viewer says "it won't play from X:XX" and that timestamp is exactly where a different-voice character starts speaking, this is almost certainly the bug.
