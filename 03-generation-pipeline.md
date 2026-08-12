# 03 — Generation Pipeline (the core deliverable)

Per stage: what Claude generates, which free tool it hands off to, and the automation tag.
Three tags used throughout, exactly as specified:

- **Fully automatable** — Claude produces the finished asset directly, nothing else needed.
- **Claude-generated + human assembles** — Claude produces the exact input (prompt/brief/text),
  a human runs it through a free tool or physically assembles it.
- **Manual-only** — no free tool eliminates this; it requires your voice, your login, or your
  hands.

Built directly from Dave Nick's documented pipeline
([source video](https://www.youtube.com/watch?v=T7NI2eyr22s)), with his paid all-in-one tool
(Solo AI) replaced by Claude + genuinely free tools throughout, per the free-tools instruction.
One thing carried over from his video deliberately: **he explicitly warns against full n8n
auto-pumping** ("do not fall for n8n automations... you're gonna get banned or shadow banned").
So unlike the old build, this pipeline is not wired through n8n at all — it's a manual, per-video
Claude conversation + a free-tool handoff, which is also simpler to actually run solo.

## Stage 1 — Topic & title selection
**Fully automatable.** Claude generates candidate topics using the Holy Trinity filter (25+ min
potential, US/AU audience appeal, 40+ demo interest) and the proven Company Man title skeletons
(see [01-positioning.md](01-positioning.md)), pulling from the backlog in
[02-first-100-videos.md](02-first-100-videos.md). Output: chosen topic + 3 title variants.

## Stage 2 — Obscure-fact research
**Claude-generated, human spot-checks recommended.** Claude researches lesser-known, specific
facts about the chosen product/company (not the generic Wikipedia summary — the "why did nobody
know that" details that give YouTube's algorithm a reason to promote something as fresh). Because
this channel makes checkable historical/business claims, run the 2-minute spot-check in
[04-approval-checklist.md](04-approval-checklist.md) rather than trusting this blind.

## Stage 3 — Script
**Fully automatable.** Claude writes the full script using retention mechanics (open loops,
curiosity gaps, a cold open that doesn't answer the title's question immediately, pattern
interrupts roughly every 60-90 seconds), built around the Stage 2 research so every episode has
at least 2-3 "did not know that" beats.

## Stage 4 — Voiceover
**Claude-generated script + human generates via free TTS.** Per Kenn: no real-voice recording —
use a free TTS voice with a generally-neutral, standard accent instead (Dave Nick's video pitches
real-voice as the differentiator, but a consistent, neutral narrator voice is the more
comfortable and lower-friction choice here, and it removes Stage 4 as a manual bottleneck almost
entirely).

**Primary tool: CapCut's built-in free Text-to-Speech** (200+ free voices, checked 2026-08-12).
Since Stage 8's editing already happens in CapCut, generating the voiceover in the same app
skips an entire export/import round-trip — paste the Stage 3 script directly into CapCut's TTS
tool, pick a standard "General American" (or similarly neutral US/AU) English voice, and it
drops straight into the timeline ready for Stage 8. Keep the *same* voice selected across every
episode for consistency/brand recognition.

*Fallback if a CapCut voice ever sounds wrong for a specific script*: Windows' built-in
Narrator/Edge "Read Aloud" or macOS's VoiceOver — free, unlimited, no character cap (unlike
ElevenLabs' free tier, which only covers ~7-8 minutes of audio a month) — export as audio and
import into CapCut manually instead.

This step is no longer a hard manual bottleneck — it's picking a voice and pasting text, not
recording and re-recording. Budget under 5 minutes per video.

## Stage 5 — Shot-by-shot visual scene list
**Fully automatable.** Claude breaks the script into numbered scenes (matching Dave Nick's
numbered-download convention so assembly in the editor is drag-in-order, not guesswork) and
writes an image-generation prompt for each one, in a consistent chosen style (flat hand-drawn,
stickman, or simple 2D — pick one and keep it consistent across the channel for brand
recognition).

## Stage 6 — Generating the actual scene images
**Claude-generated prompts + human executes.** I don't have an image-generation tool available,
so Stage 5's prompts need to run through a free tool you control:
- **Microsoft Designer / Bing Image Creator** (free, DALL-E-based, no visible watermark, high
  daily generation allowance) — primary recommendation for the actual scene art.
- **Canva free tier** (Magic Media/Dream Lab, limited monthly generations) — secondary, useful
  for consistent branded overlays (title cards, the channel's recurring "Verdict"-style graphic
  if one gets added later).
Paste each numbered prompt in, download in order, and the numbering keeps assembly mechanical.

## Stage 7 — On-screen text / captions
**Fully automatable (instructions) + mechanical execution.** Claude marks which words/phrases in
the script should get on-screen emphasis (numbers, product names, surprising facts) — CapCut's
free auto-caption feature (auto-transcribes the Stage 4 voiceover) handles the actual timing
mechanically, so this stage is really just telling CapCut which words to bold/highlight once
captions are auto-generated.

## Stage 8 — Editing assembly
**Manual-only, but mechanical, not creative.** In CapCut (free): drop the Stage 4 voiceover
track, drag Stage 6's numbered images into order and stretch/trim each to match the voiceover
pacing at that point in the script, run auto-captions, apply the Stage 7 emphasis notes. This is
the one place Dave Nick's own video calls out — "you literally just have to drag and drop them
into your video editing software" — as a mechanical step once the assets exist, not a creative
one. Budget 30-45 minutes once the workflow is familiar.

## Stage 9 — Thumbnail
**Claude-generated brief + human executes.** Claude writes a specific thumbnail brief (subject,
expression/imagery, text overlay, color contrast) matched to the chosen title. Run the
background image through Microsoft Designer/Bing (Stage 6's tool) and add title text + branding
in Canva's free tier.

## Stage 10 — Title / description / tags / chapters
**Fully automatable.** Claude generates final title (from the 3 Stage 1 variants, picking or
refining), a description with timestamped chapters (Dave Nick flags chapters as a real retention
and search-ranking lever — a chapter can rank in Google search independently of the full video),
and tags, ready to paste directly into YouTube Studio.

## Stage 11 — Render + upload
**Manual-only, unavoidable.** CapCut export (free) and the YouTube Studio upload itself need your
device and your logged-in session. This is the true end of what free tools + Claude can
eliminate — everything upstream of this line is either fully generated or reduced to mechanical
assembly.

## The handoff folder
Every video gets one folder, `ep##-[topic-slug]/`, containing:
```
01-topic-and-titles.md
02-research-notes.md
03-script.md
04-voiceover.mp3 (added by you after Stage 4)
05-scene-prompts.md
06-scene-images/ (added by you after Stage 6, numbered)
07-caption-emphasis-notes.md
08-thumbnail-brief.md
09-title-description-tags.md
```
Everything except `04-voiceover.mp3` and the contents of `06-scene-images/` is something Claude
hands you directly. Drop those two in, and CapCut assembly (Stage 8) is mechanical.

## Where this genuinely can't be fully automated (stated plainly)
With voiceover now handled by free TTS instead of a real recording, the only structural
manual-only step left is **your hands on the editor and the upload button** (Stages 8 and 11) —
dropping the numbered scene images and TTS audio into CapCut, trimming to match pacing, and the
YouTube Studio upload itself. No free tool removes that — Dave Nick's own video is explicit that
anyone claiming otherwise ("just use n8n and it posts itself") is selling something that doesn't
work and risks the channel getting shadowbanned or demonetized for templated/automated-looking
output. That warning is about *posting* automation specifically, not about using a TTS voice —
Dave Nick's own channels use AI voices too, real-voice was a preference he stated, not a
requirement.
