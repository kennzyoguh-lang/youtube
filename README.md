# 04 — YouTube Automation: "Forgotten Tech" on Classink

Runs on Kenn's existing channel, **Classink**
([@classinkdigitaledu](https://www.youtube.com/@classinkdigitaledu), confirmed live
2026-08-10: 84 subscribers, 2 videos). This is the **second** system built for this channel —
see `archive-ai-money-analyst/` for the first one (an AI-tool-review, affiliate-first channel),
which was fully scrapped 2026-08-12 in favor of this build, not extended or merged with it.

## The pivot, briefly
Built from Dave Nick's documented method,
["$400,784.99 from 1 faceless channel w/ Claude AI"](https://www.youtube.com/watch?v=T7NI2eyr22s)
(full transcript reviewed, not just the description). Faceless, long-form only (never Shorts —
Dave Nick's explicit warning, not a style preference), simple AI-animation slideshow videos,
AdSense-primary monetization instead of affiliate-first, and — importantly — **not run through
n8n at all**. The source video explicitly warns against full pipeline automation ("do not fall
for n8n automations... you're gonna get banned or shadow banned"), so this is a manual,
per-video Claude conversation + free-tool handoff instead of the old build's n8n-wired workflow.

## Niche: Forgotten Tech
The rise, fall, and hidden numbers behind gadgets, platforms, and tech products that were once
huge and vanished — BlackBerry, Napster, Blockbuster, Segway, Zune, and 95 more, all real,
checked topics (see [02-first-100-videos.md](02-first-100-videos.md)). Picked via "niche
quilting": Company Man's (1.8M subs) proven title skeletons, applied to a tech-specific market
instead of companies-in-general. Full reasoning in
[01-positioning.md](01-positioning.md).

## The files
1. [01-positioning.md](01-positioning.md) — niche, named competitors and the real gap between
   them, target viewer, persona (voice-only, since faceless), 5 content pillars
2. [02-first-100-videos.md](02-first-100-videos.md) — 100 real, specific video ideas across the
   5 pillars, ordered by growth potential
3. [03-generation-pipeline.md](03-generation-pipeline.md) — **the core deliverable**: every
   production stage tagged Fully automatable / Claude-generated + human assembles / Manual-only,
   with the specific free tool named at each stage, ending in a per-video handoff folder spec
4. [04-approval-checklist.md](04-approval-checklist.md) — under-5-minute pre-publish review
5. [05-growth-system.md](05-growth-system.md) — cadence, size-based benchmarks, free-tool
   title/thumbnail testing
6. [06-monetization-stages.md](06-monetization-stages.md) — AdSense-primary revenue by stage,
   plus a genuine synergy with the existing `02-digital-product/` PDF-workbook pipeline for the
   post-YPP digital-product upsell
7. [07-weekly-calendar.xlsx](07-weekly-calendar.xlsx) — first 12 weeks scheduled (episodes 1-12,
   all Pillar 1 "Rise & Fall," starting 2026-08-13), with generation date, your approval
   checkpoint, and publish date per video
8. [08-analytics-review.md](08-analytics-review.md) — weekly/monthly review template, feeding
   winners and losers back into the backlog ordering

## What's actually automated vs. what's yours (the honest version)
Every stage up through script, scene-image *prompts*, caption emphasis notes, thumbnail brief,
and title/description/tags is something Claude generates directly — no tool, no account, no
login needed on your end for any of that. Voiceover uses a free, neutral-accent TTS voice built
into CapCut (per Kenn: no recorded voice) — paste the script in, pick a voice, done, so it's not
a real manual bottleneck either. What's left structurally yours, not because of a tooling gap but
because no free tool (or any tool) replaces it: **your hands on the editor and the upload
button** — dropping assets into CapCut, trimming to pacing, and the YouTube Studio login are
mechanical once assets exist, but they're still physically yours to do.

Everything else in between (running scene-image prompts through a free generator, building a
thumbnail in Canva) is Claude-generated input handed to a free tool you run — see
[03-generation-pipeline.md](03-generation-pipeline.md) for exactly which tool at which stage.

## Assumptions flagged for correction
- Niche picked via "Forgotten Tech" per your direction to model this on Dave Nick's video — if
  the actual intent was narrower (e.g. specifically retro *computing* hardware, not consumer
  gadgets/platforms broadly), say so and the backlog reorders easily.
- Cadence assumes 1 video/week to start (matching Company Man's real current pace), scaling to
  2/week once the CapCut assembly step is comfortable — not assumed from day one.
- YPP thresholds (500 subs/3 videos/3,000 hrs Tier 1; 1,000 subs/4,000 hrs Tier 2) carried over
  from prior research — worth reconfirming against YouTube's current Partner Program page before
  treating them as fixed targets, since policy specifics move.
