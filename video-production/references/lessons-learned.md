# Lessons Learned — Video Production

Hard-won lessons from producing 20+ educational videos. Read this before your first video to avoid repeating these mistakes.

---

## 🔴 Critical (caused batch failures)

### 1. API keys in source code
**What happened:** An API key was committed to a public GitHub repo → automatically revoked → an entire batch of videos rendered with silent audio.
**Fix:** Always read keys from environment variables (`process.env.ELEVENLABS_API_KEY`). Never hardcode.

### 2. `__dirname` vs CWD path bug
**What happened:** `assemble.js` and `tts_with_asr.js` used `path.join(__dirname, ...)`, so they always read/wrote to the skill's own directory, not the project directory. Result: a batch of videos used stale slides from a different project.
**Fix:** Scripts now default to CWD. Always verify by checking `video.mp4` frame output matches your current slides.

### 3. Skipping visual verification
**What happened:** Videos were "successfully" assembled but used wrong slides. Nobody checked until the final review.
**Fix:** After assembly, extract a frame (`ffmpeg -ss 3 -i video.mp4 -frames:v 1 verify.png`) and visually compare.

### 4. Font size too small
**What happened:** A batch of videos used 16–24px body text — "completely unreadable on mobile." All had to be redone.
**Fix:** Minimum body text 32px. Title ≥72px. Always verify with an image tool at mobile preview size.

---

## 🟡 Quality Issues

### 5. Silent audio (low bitrate)
**What happened:** FFmpeg produced video with 2kbps audio — technically present but inaudible.
**Fix:** Always use `-b:a 192k` in FFmpeg. Always check with `ffprobe` after assembly.

### 6. TTS pronunciation errors
**What happened:** The TTS engine misread English words mixed in Chinese text, and got number pronunciations wrong.
**Fix:** ASR verification is mandatory (threshold ≥ 0.85). Write TTS-friendly text from the start.

### 6b. Whisper ASR false-alarms on cloned/custom voices — don't loop forever; verify the words, ship on redundancy
**What happened:** On a number-dense video, several slides failed the 0.85 ASR gate, stuck at 78–84% even after 5–6 retries. They were the dense number/connective slides. Whisper kept mis-transcribing the voice's homophones (e.g. "二十次裡"→"而是磁力", "圍欄"→"蔚藍", "重設"→"中射"), so the *similarity score* tanked even though the *audio was correct*.
**How to tell a false-alarm from a real defect:** transcribe the kept audio and read it — check whether the KEY words/numbers come through. If the critical tokens are present and only connective tissue is garbled (a homophone like wéilán/wèilán), it's Whisper, not the TTS.
**The real fix is two-part:**
1. **Reword only the genuinely-risky words** (audio actually wrong): e.g. a word heard as a completely different word (different consonants AND vowels) → swap it. Add breath commas.
2. **Then ship on triple redundancy, don't chase 85% forever:** the slide shows the exact number visually + the subtitle uses the **narration original text** (not Whisper output) + the audio. So even if the audio is slightly mushy, the viewer simultaneously reads the correct number on screen. Accept the best-scoring attempt for stubborn-but-correct slides (keep the BEST attempt, not the last).
**Why:** burning extra TTS rounds on a documented voice-level Whisper weakness is wasted; the subtitle/slide layer already guarantees on-screen accuracy.

### 7. Slide content doesn't match narration
**What happened:** Slides showed 6 bullet points but narration only covered 3. Viewer confusion.
**Fix:** Write narration first → design slides to match. Or cross-check every slide after both are done.

### 8. Empty whitespace in slides
**What happened:** Content occupied only 60% of the 1920×1080 canvas. Looked unprofessional.
**Fix:** Don't use `max-width` to constrain containers. Use `padding: 60–80px` and let content fill the space.

### 9. Content pushed to top
**What happened:** Fixed `padding-top` made content cluster in the upper half with a blank lower half.
**Fix:** Use flexbox centering (`display:flex; align-items:center; justify-content:center`).

---

## 🟢 Process Improvements

### 10. Multi-version strategy
Making 2–5 versions of a video for the reviewer to choose from is faster than making one, getting feedback, and iterating. One evening can produce many videos this way.

### 11. Always re-read the skill
Before every video session, re-read SKILL.md. Don't rely on memory of old versions — the skill evolves.

### 12. Sub-agents and video production
When spawning a sub-agent to make a video, the task prompt must explicitly say "read the video-production skill first." Otherwise the sub-agent will skip the pipeline.

### 13. ASR threshold history
- Started at 0.60 — too lenient, errors were audible.
- Raised to 0.85 — much better.
- Important videos: target 0.90+.

### 14. FFmpeg `-tune stillimage`
Reduces file size dramatically for slide-based videos (static images + audio). Always use it.

### 15. `fontstyle=italic` bug
FFmpeg `drawtext` with `fontstyle=italic` caused rendering errors. Remove italic from drawtext filters.

### 16. 1920×1080 vs 1280×720
On some cloud platforms, 1920×1080 caused FFmpeg to output 0-byte files. If this happens, try 1280×720 instead.

### 17. Whisper subtitle alignment
Whisper's Chinese transcription has errors, but its timestamps are (usually) accurate. Solution: use Whisper timestamps + original script text, aligned by character-proportion mapping. (See the silencedetect-based method below for cloned/rough voices where even the timestamps drift.)

### 18. Subtitle font size balance
- FontSize ≥16: blocks slide content at the bottom.
- FontSize ≤12: invisible on mobile.
- **FontSize=14 with MarginV=6**: best balance found.

### 19. Audio padding
Add ~1.0 second of silence after each slide's audio. Gives viewers time to read before the next slide. Adjustable in config.

### 20. Google account automation
Google blocks all automated browser logins (Playwright, Puppeteer, CDP). YouTube uploads must use a pre-authenticated browser session, not a fresh login flow.

### 21. 🔴 Subtitle timing: use clip duration, NOT audio + padding
**What happened:** Subtitle script calculated slide offsets as `audioDur + 1.0s padding`. But FFmpeg's `-shortest` flag makes actual clip duration ≈ audioDur (no padding added to the clip). Result: subtitles drifted +1 second per slide. By slide 16, subtitles were **15 seconds late**.
**Fix:** Always use `ffprobe` on the actual `temp/clip_XX.mp4` files to get the real clip duration. Never assume clip duration = audio duration + padding.
```
// CORRECT
clipDur = ffprobe("temp/clip_01.mp4")  // e.g., 16.579s

// WRONG
clipDur = audioDur + 1.0  // e.g., 17.579s — 1 second too long!
```

### 22. Slide-narration alignment
**What happened:** A script had 16 narration segments but the slide content didn't match 1:1 (two segments mapped to one slide topic, causing all subsequent slides to be off by one).
**Fix:** Before TTS, verify each narration segment against its corresponding slide PNG using image inspection. If a topic needs two narration segments, either merge them or split the slide.

---

## Generated full-frame slides (text-to-image models): two gotchas

When generating an entire deck as full-frame images with a text-to-image model (e.g. a white-background hand-drawn teaching style):

**1. The safety system will sometimes false-block (`moderation_block`, HTTP 400).** Common triggers: military imagery (soldiers, flags), human figure + death/no-return metaphors (read as self-harm), "feeding itself"-type phrasing. Workaround: switch to **pure-object / abstract imagery (drop the human figure) + neutral wording** and retry; some blocks are stochastic, so **the same prompt retried once often passes**. You can run lanes in parallel (≤4–5) to speed up; pick out the failures afterward and regenerate.

**2. Generated slides are usually full-frame 3:2 with text near the bottom → burning subtitles directly will cover the slide's own text.** (HTML slides can reserve a safe area; generated images can't.) Fix: pad each slide with a bottom subtitle band before assembly:
```
ffmpeg -i slide.png -vf "scale=1410:940:flags=lanczos,pad=1920:1080:255:0:color=white" out.png
```
→ slide sits in the top 940px, bottom 140px is a white band for subtitles (MarginV≈22), fully separated from slide content. On white-background slides the left/right white padding is invisible.

**3. Numbers/Chinese render surprisingly accurately** — but **still eyeball every slide** with an image tool. Regenerate any with typos / garbled / wrong numbers.

**4. The model will invent fake numbers / repeat background text / make content-word typos.**
- Given a "scorecard / breakdown table," it will **fill rows with numbers that don't exist**. Prompt must explicitly say "only these numbers may appear; leave other rows blank or draw a dash; do not fill any other number."
- "Faintly write X in the background" → it **prints X a dozen times** into a smear. Use "leave the background blank, don't repeat any text."
- Content words get typos and required numbers get dropped → eyeball each, regenerate the single bad slide, and in the prompt name the exact fix ("write 奏 not 泰; both 71 and 53 must appear").

---

## 🔴 "Source X never said that" — don't reconstruct content without the real transcript

The most painful lesson on "explain/react to a YouTube video"-type videos: **if you can't get the source video's transcript and reconstruct the content from title + comments + domain knowledge, you WILL fabricate points the source never made.**

**Fix (always do this first): pull the real transcript with yt-dlp, don't reconstruct.**
```
yt-dlp --skip-download --write-auto-subs --sub-langs "zh-TW" --sub-format json3 -o "out.%(ext)s" "<url>"
# falls back to vtt if no json3; --list-subs shows available languages/formats
```
- yt-dlp improves over time — **retry it every time** even if it failed before (timedtext / UI panel / third-party sites / innertube routes get blocked and unblocked).
- YouTube auto-caption vtt has **rolling duplication** (each line re-emits the accumulating sentence). De-dup: strip inline `<…>` tags from each cue → drop the "is-prefix-of-next-line" half-sentences → global de-dup of repeated lines; then merge ~8 lines into a paragraph for readability.
- When locating a comment/paragraph, take a snippet from **the opening few characters**, not the middle/end (long comments get collapsed; later text isn't in the DOM).

**Cross-check external numbers by reading the original blog/paper directly** (WebFetch). Confirm every number you're putting in the video. Distinguish "what the report says in black and white" vs "what the source person paraphrased verbally" vs "what you extrapolated," and attribute correctly.

**Root rule: every "someone said X" point in the video must point to that exact line in a transcript/source. Can't point to it → don't put it in.** Reconstruction ≠ quotation.

---

## Batch-producing many videos: serialize heavy-API contention; don't blindly kill node

Learned producing several videos back-to-back in one session:

**1. 🔴 Don't run Whisper at the same time as batch text-to-image generation.** Running "4 parallel image generations" + a Whisper subtitle step at once → the Whisper requests **hang indefinitely** (the parallel image jobs saturate bandwidth/quota; Whisper never responds). If the subtitle script has **no timeout**, it gets stuck on a slide forever.
- **Rule: only run ONE kind of "heavy API" at a time** — either a batch of image generations (≤5 parallel OK) or one Whisper step (TTS's ASR, or subtitle generation). **Image generation vs pure-local ffmpeg (pad/assemble/burn) CAN run in parallel** (different resources).
- **Each video's phases:** ① image phase (slides + cover) → ② Whisper phase (TTS) → ③ local phase (assemble) → ④ Whisper phase (subtitles) → ⑤ local phase (burn/thumbnail). Across a multi-video pipeline, don't let the next video's image phase land on the previous video's Whisper phase. In practice, serializing per video is most reliable.
- **Mitigation:** add a timeout to every Whisper request (`r.setTimeout(90000, () => r.destroy(...))`) → on timeout, fall back to proportional alignment (so it never hangs forever). Cache word timestamps per slide (`temp/words_NN.json`) so a re-run only re-fetches the missing slide.

**2. 🔴 Don't use `Stop-Process -Name node` / `taskkill /IM node.exe` to clear a hang.** That kills **every** node process on the machine — including unrelated ones from other sessions (a background server, another task's worker). Killing node doesn't corrupt data, but you may take down someone else's service.
- **Instead:** first `Get-Process node | Select Id,StartTime` to see clearly, then `Stop-Process -Id <PID>` for just that one; or stop the specific background task. If you did kill something unrelated, report it.

**3. TTS homophones stuck at 0.85 but the audio is actually correct** (you can hear it's fine). The ASR-wrong characters are **homophones / near-homophones** of the right ones → audio is correct, accept it. If a long sentence has many near-homophones and the score dips low (<0.82), shorten the sentence / reduce keyword repetition, then re-synthesize that one slide (best-of-5). Read brand/English terms in Chinese; keep the precise English name as on-slide visual only.

**4. Batch efficiency mindset:** narration is the creative core — write it yourself. Slide-gen / cover-gen / scaffolding scripts can be written ahead during the "waiting for the previous render" gap (pure local, no contention). Cover: generate at 1536×1024 → `ffmpeg scale+pad` to a 1280×720 white-background thumbnail (the white side bars blend into white). Text-to-image renders Chinese + English + numbers + rare characters reliably, **but still eyeball every slide.**

**5. 🔴 Narration punctuation density = TTS pause density.** Root cause: a naive `stripPunctForTTS()` that replaces **every** punctuation mark (，、。！？ etc.) with a single space before sending to TTS — and Chinese TTS inserts a pause at every space. So the more commas in your narration, the more pauses → machine-gun choppy delivery. **The worst offender is fragment-style short commas** ("今天，我帶你看…" "對，那顆按鈕…"): a comma 2–4 characters after the start of a sentence = an abrupt pause.
- **Writing rule:** write narration to be *read aloud* — put punctuation only at **natural breath points** (one meaning-group every ~8–22 chars), no comma right after a leading conjunction, merge consecutive short clauses into smooth longer sentences. Enumeration pauses (`A、B、C`) are **intentional rhythm** and can stay.
- **Verification:** after re-synthesizing, compare **total duration** — fewer pauses = noticeably shorter total. The ear is the final arbiter.
- Note: English embedded in Chinese **with surrounding spaces** also produces a pause each; a single abbreviation's small pause is acceptable, but don't pack a passage with spaced-out English. Subtitles (SRT) still pull the punctuated version from `narration.json`, so trimming narration punctuation doesn't affect subtitle display — only the voice rhythm.
- **Alternative:** if you prefer to KEEP the natural pauses of 。，！？, use a `stripPunctForTTS` variant that only strips bracket-type symbols (（）「」 etc.) and leaves sentence punctuation intact, rather than blanking everything.

---

## 🔴🔴 Splicing clips that "won't play" — the real fix

**Symptom:** after concatenating slide clips with external real video segments, VLC/ffmpeg play fine, but **some strict players (Windows built-in Movies & TV / Media Player) say "can't play this."**

**Root cause (two together):**
1. Using **concat demuxer + `-c copy`** to join clips from different sources → each AAC segment has its own encoder priming/edit list, and timestamps are discontinuous at the join; combined with per-segment parameter set (SPS/PPS) differences, picky players refuse.
2. Burning subtitles with **`-c:a copy`** → keeps that broken audio untouched.
3. Output not faststart (`moov` after `mdat`).
> ⚠️ `ffmpeg -v error -i x.mp4 -f null -` scanning **does NOT report an error** (ffmpeg is lenient), so "scans clean" ≠ "plays." Verify faststart directly and test in a strict player.

**The cure (for mixed-source, always do this — stop using concat demuxer copy):**
- Use a **concat FILTER** (`filter_complex ...concat=n=N:v=1:a=1`) to decode + re-encode into **one continuous stream** in a single pass — no per-segment priming/parameter changes.
- **Normalize each input first:** `scale=1920:1080:...,setsar=1,fps=30,format=yuv420p` + `aformat=sample_rates=44100:channel_layouts=stereo,asetpts=N/SR/TB`.
- **Always re-encode audio** (`-c:a aac -b:a 192k -ar 44100 -ac 2`), never `-c:a copy`.
- Burn subtitles in the **same pass** (`[vc]subtitles=...[v]`).
- Always add **`-movflags +faststart`**.

**Bonus:** narration (e.g. ~−25 LUFS) and external footage (loudnorm −16) differing by ~10 dB is jarring → also apply `loudnorm=I=-16:TP=-1.5:LRA=11` to the narration clips so the whole video is aligned to −16.

---

## TTS-text / display-text separation, and other voice gotchas

1. **Version numbers like "4.5 / 4.8": TTS must say "point."** Keep `4.5` as the displayed/subtitle text, but feed TTS the spelled-out form (`四點五`). General pattern: **separate the TTS-fed text from the displayed text** when a token reads wrong.
2. **Keep heteronyms out of narration.** If Whisper's transcription of a heteronym wobbles across retries, that's a sign the pronunciation is unstable → reword (e.g. avoid 重 chóng/zhòng ambiguity). Scan for heteronyms (還/重/長/得/行…) at script-writing time using `heteronyms.json`.
3. **When a specific character is heard wrong, feed TTS a homophone but keep the correct character in subtitles** (same TTS-text/display-text separation pattern).
4. **libass FontSize scales by PlayResY=288.** `force_style FontSize=30` at 1080p ≈ 112px tall; a dark HTML-style slide needs FontSize=18 + MarginV=12 to avoid covering the footer (the 30 + MarginV=30 combo is for the 140px white-band padded layout).
5. **Two videos sharing the same audio:** the Whisper words cache (`temp/words_NN.json`) can be copied straight to a second project — gen_subtitles re-runs zero fetches.

---

## "發呆"-class TTS landmines, and width-aware subtitle wrapping

1. **Some everyday words are TTS landmines** because the engine reaches for an archaic reading (e.g. 呆 read as `ái`). Tell: **synthesize the same sentence several times and check ASR — if it gets the SAME character wrong consistently, the TTS is genuinely wrong; if it's wrong randomly with near-homophones (tone-level), it's an ASR false-alarm** (the phonemes are right, accept it). Reword the genuine landmine.
2. **Subtitle single-line cap must be computed by DISPLAY WIDTH, not character count** (CJK=1, Latin/space=0.5). At FontSize=30 scaled by PlayResY=288 (~112px/char), a 1920px line fits ~16 full-width chars. Overflow auto-wraps to two lines and covers the slide's bottom text. **Never break inside an English word** when wrapping.
3. **Quotes a review agent gives you must be grep-verified against the original trace.** If an agent hands you a "verbatim quote," confirm it really appears in the source file — agents paraphrase. Same rule as the transcript one: every "someone wrote/said X" in the video must point to that exact line.
4. **Disclosure consistency:** if the video's middle implies the subject-matter expert "asked / saw the result," the ending disclosure must NOT say "they never saw it" (self-contradiction). Say only "they did not plan the experiment for me; the experiment design is my own and may contain errors."

---

## Number-dense narration: add a pinyin second-gate to the ASR check

**The 0.90 ASR threshold causes mass false-failures on number-dense narration**: Whisper writes Chinese numbers as Arabic digits (五百六十五→565, 兩百五十二→252), so character-overlap similarity is hammered; plus same-sound-different-tone homophones (誠實→程式, 灌水→關稅, 腰斬→要斬). **Solution = a second gate** that:
1. strips ALL digit characters from both sides (0-9 plus 〇一二三四五六七八九十百千萬兩億), then
2. computes a tone-less pinyin (`lazy_pinyin`) multiset similarity ≥0.90.

**A correct Arabic number appearing in the ASR output (565 / 252) is itself positive evidence the number was pronounced right**, not an error. Hang this second gate on any number-heavy video and you save five-retry re-synth costs.

---

## Inserting slides at the FRONT of a finished video — renumber + reuse, don't rebuild

When asked to "add 2 segments at the beginning" of a reviewed video, the cheapest, least-destructive approach:
1. **Renumber existing assets in REVERSE:** `for i in N..1: mv slide_i -> slide_(i+k)`, moving `slides/slide_NN.png`, `audio/slide_NN.mp3`, `temp/words_NN.json` together. **Must go in reverse** or you overwrite. k = number of new slides (e.g. k=2 maps old 1..14 → 3..16).
2. **Generate + voice only the k new slides** (a separate intro script for index 0..k-1); reuse all existing images + audio + subtitle word-cache.
3. Update `narration.json` to the full N+k segments; re-pad → assemble → gen_subtitles (auto-reuses the renamed `temp/words_NN.json`, only fetches the new slides) → burn.
4. Re-extract 2–3 frames to verify the new slides' subtitles + transitions.

This skips regenerating the existing images (~6 min) and re-voicing the existing TTS (with slow ASR retries), and avoids new garbled text appearing when re-generating already-verified slides.

**Companion lesson:** write every number the narration cites into a RESULTS.md as the single source of truth; before publishing, run an adversarial review pass over every model-size/label claim (a classic catch: writing "the bigger model got 100%" when the 100% was actually the *mini* model — the genuinely bigger model did NOT hit 100%).

---

## Mixing two TTS providers? Resample first

When a single video uses **two different TTS providers** (e.g. one for the main narrator + a different engine for a second character's voice, or a cloud API + a self-hosted cloned voice), their default sample rates DIFFER:

| Provider | Default sample rate |
|---|---|
| ElevenLabs `eleven_multilingual_v2` mp3 | 44100 Hz |
| OpenAI `tts-1` / `tts-1-hd` mp3 | 24000 Hz |
| Some self-hosted engines (e.g. GPT-SoVITS v2ProPlus) | 32000 Hz |

If you concat clips with mismatched sample rates, ffmpeg won't error but **some players (Windows built-in player, certain web players) will choke at the transition point** — the user reports "the video won't play from a certain point." VLC usually plays through but with a glitch.

**Fix:** resample the off-rate mp3 to a uniform rate BEFORE running `assemble.js`:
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
**Detection:** if a viewer says "it won't play from X:XX" and that timestamp is exactly where a different-voice character starts speaking, this is almost certainly the bug.

**Cloned-voice segment tips (when switching from the main voice to a cloned one mid-video):**
- Feed long narration **one sentence per line** to the clone engine (short-sentence nocut is stable; whole-paragraph nocut is not), then per-slide concat the outputs (ffmpeg `silenceremove` head/tail trim + `apad=pad_dur=0.3` between sentences + `concat`).
- Verify each sentence wav has no near-zero duration (an early-stop truncation signal).
- At the switch point, the narration should say out loud "from this sentence on, the voice you hear is the one I made."

---

## Subtitle alignment for rough / cloned voices: do NOT use Whisper word timestamps

**Symptom (reviewer says "the narration and subtitles don't line up in a lot of places"):** the classic `gen_subtitles.js` uses Whisper word timestamps to place subtitles. On a **slightly rough cloned/fine-tuned TTS voice with end-of-sentence noise**, Whisper's word timestamps collapse (all crammed into the first ~30s) or exceed each clip's length → subtitles **jump backward, cross clip boundaries, emit illegal `,1000` milliseconds**. Whisper simply can't time these voices accurately.

**Fix = drop Whisper entirely; use silencedetect + character-width proportion:**
1. **Text** = `narration.json` original (never use ASR as subtitle text — ASR mishears).
2. **Timing** = `ffmpeg silencedetect=noise=-36dB:d=0.16` to find each audio's "natural pauses"; onset = end of leading silence, speechEnd = start of trailing silence; interior pauses become "subtitle line-break points."
3. Distribute line breaks by **character width** (CJK=1, alphanumeric=0.5) proportionally within [onset, speechEnd], then **snap each break to the nearest real pause** (tolerance ~0.75s, each pause used once), with a minimum 0.5s per line (`MIN_GAP`).
4. Offset each slide by its **actual clip duration** (not mp3 duration, which accumulates drift).
5. Fix the `fmt()` ms carry bug: when `ms>=1000`, carry into seconds (`Math.round(frac*1000)` can yield 1000).
6. **Guarantees** monotonic, non-overlapping, in-bounds (pure geometry, zero API, offline, stable for any length — no Whisper 30s-window problem).

**How to verify subtitle alignment without ears:** sample a few 6s windows, `ffmpeg -ss T -t 6` to slice the audio → Whisper ASR → check that the spoken words all fall inside the current subtitle text (character overlap). 85%+ = aligned. (The misses are mostly window-edge clipping into the next sentence, English words dropped by ASR, or ASR mishearing — not a real misalignment.) This catches timeline offset better than eyeballing frames.

**Note on assemble's `-loop 1 ... -shortest`:** the clip is capped at audio length by `-shortest` (the config's padding doesn't actually apply). So the gap between slides is "tail silence of one + leading silence of the next," not a fixed padding. Offsetting gen_subtitles by actual clip duration is immune to this.

**Cloned-voice onset-swallow:** some clone engines randomly swallow the leading phrase before the first comma of a sentence-split segment. Fix = rewrite that sentence to start with a disposable filler word ("原來，…" / "後來，…") so swallowing it costs no meaning; then best-of-N regenerate and pick the one with intact onset + highest similarity.
