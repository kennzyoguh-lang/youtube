# 05 — Production Pipeline: n8n / Claude API / Higgsfield

Importable skeleton: [n8n-workflow.json](n8n-workflow.json) (updated to match this file —
three manual triggers, three human gates, never auto-publishes or auto-cross-posts).

## The constraint this entire pipeline is designed around

YouTube's 2026 inauthentic-content policy enforces hard against "generic/templated content
with minimal variation between videos" — 16-18k+ channels suspended in the first enforcement
wave. An automation pipeline is structurally the highest-risk pattern for exactly this bucket.
The fix isn't avoiding automation — it's making sure the one piece that can't be templated (a
real human actually forming an opinion about the tool) stays real, while everything mechanical
around it is automated. That's the design principle behind every stage below.

## Stage by stage

| # | Stage | Who/what does it | Claude API's role |
|---|---|---|---|
| 1 | **Research** | n8n trigger → Claude API | Produces a *research brief* (what the tool does, pricing, features, limitations) — explicitly raw material, not a script. Claude cannot browse the live tool, so the brief flags anything that needs hands-on verification. |
| 2 | **Hands-on trial** (human, ~10-20 min) | You, screen-recording | None — this is the one stage that cannot be automated. You use the tool, record the screen, and write 3-5 real reactions. See "the honest tension" below. |
| 3 | **Script** | Claude API, fed your real reactions | Drafts the full Hook→Setup→Value→Payoff→CTA script using the template in [03-video-engine.md](03-video-engine.md) — 3 hook options, pattern-interrupt markers, Verdict Meter + skip-this beats, lead-gen-primary CTA. Output is a *draft* for you to edit, not a final script. |
| 4 | **Title/thumbnail concepts** | Claude API | Drafts 3 titles + 3 thumbnail concepts per the formulas in 03-video-engine.md — you pick, YouTube Studio's native A/B test does the rest (see [04-growth-system.md](04-growth-system.md)). |
| 5 | **Voiceover** | ElevenLabs (or your chosen TTS), triggered from n8n | Not Claude — TTS reads your *edited* script, not the raw draft. |
| 6 | **Visuals (Higgsfield)** | Higgsfield API, triggered from n8n | Not Claude — generates supplementary, stylized (non-photorealistic) cutaways/B-roll only. Main footage is always your real screen-recording; Higgsfield fills the gaps a screen-recording alone can't (intro stingers, price-comparison graphics, transition visuals). |
| 7 | **Edit/assembly** (human) | You, CapCut or DaVinci Resolve | None — combining screen-recording + voiceover + Higgsfield cutaways + Verdict Meter overlay + chosen thumbnail. Templated project file speeds this up after episode 1 without making the *content* templated. |
| 8 | **Publish** (human, always) | You, in YouTube Studio | None — this is a hard gate by design. You check the altered-or-synthetic-content box on any photorealistic clip, add the affiliate disclosure in the description, add the Classink Consultancy/Vela link, and publish. Nothing in this pipeline is capable of publishing on its own. |
| 9 | **Repurpose (Shorts/Reels/TikTok)** | Claude API drafts captions; you clip and cross-post | Claude identifies 2-3 clip-worthy moments from the published script (at the pattern-interrupt markers) and drafts a hook line + caption per platform, using the Shorts title formulas. You do the actual clipping (Opus Clip/CapCut auto-clip) and native cross-posting — each platform needs its own login and performs better with a native upload than a re-shared link. |

## Running this on free tiers (per Kenn's instruction — no paid tool spend for now)

Checked current free-tier limits (2026-08-10) — two of them don't actually sustain the 1/week
cadence, so the pipeline defaults below change until there's revenue to justify upgrading:

- **ElevenLabs free tier**: 10,000 characters/month (~7-8 minutes of audio), no rollover, no
  top-ups without upgrading. ([Coda One, ElevenLabs Pricing 2026](https://www.codaone.ai/blog/elevenlabs-pricing-guide-2026/)) A single long-form script (5-7 min spoken) already uses most or all
  of that monthly budget — it does not cover weekly episodes. **Default instead: record your
  own voice** for the voiceover. This is free, has zero disclosure ambiguity (no synthetic
  voice at all), and arguably strengthens the "genuine operator opinion" positioning this whole
  persona is built on. Keep ElevenLabs' free tier in reserve for Shorts captions/short clips
  only, where the character count is small enough to fit.
- **Higgsfield free tier**: 10 credits/day (~1 clip/day), watermarked output, basic models
  only. ([blog.segmind.com, Is Higgsfield Free? 2026](https://blog.segmind.com/higgsfield-ai-free-use/)) A visible watermark isn't acceptable on published cutaways. **Default instead: build
  cutaways/graphics (Verdict Meter overlay, price-comparison graphic, intro stinger) in Canva's
  free tier** — it already includes Magic Design and Magic Write on a real (if limited) free
  allowance, and produces clean, non-watermarked, brand-consistent graphics without touching
  Higgsfield credits at all. Reserve Higgsfield's free tier for an occasional genuinely-AI-
  generated cutaway where the watermark can be cropped out of frame or isn't the point.
- **n8n**: self-host on your own machine, not n8n Cloud — free, and this pipeline doesn't need
  Cloud's uptime guarantees for a weekly manual-trigger workflow.
- **CapCut / DaVinci Resolve**: already free, no change.
- **The AI tools under review**: where an episode allows it, default your hands-on trial to the
  tool's own free tier first (this is also genuinely better content — "is the free tier enough"
  is exactly the money-conscious angle this channel's target viewer wants answered, and several
  episodes already in the backlog are built around exactly that question, e.g. episode 47
  Fathom, episode 80 Frase).

## The honest tension (repeated from the prior build, still true)

You asked for something that runs with near-zero ongoing time. The policy — and, frankly, what
makes a review channel actually good — both require a genuine hands-on opinion on each tool.
Those two goals conflict at the margins: a pipeline that is 100% "AI researches, AI scripts, AI
voices, you just click publish" is close to exactly the pattern that gets three-striked. Stage
2 above is the one piece that stays manual on purpose. Everything else — research, script
drafting, title/thumbnail drafting, voiceover, supplementary visuals, and repurposing captions
— is automated.

## Quality-control checklist before anything publishes

Built into [n8n-workflow.json](n8n-workflow.json) as a sticky-note gate between assembly and
the "notify ready" step — repeated here for reference:

- [ ] **Fact-accuracy**: every pricing/feature claim re-checked against the tool's current
      site — the research brief can be stale by the time you film, and AI tool pricing changes
      often.
- [ ] **Hands-on authenticity**: the reaction segment is your real trial, not left as
      placeholder/AI-invented text.
- [ ] **Disclosure compliance**: affiliate disclosure in the video description (not just
      spoken once), altered-or-synthetic-content box checked on any photorealistic
      Higgsfield-generated clip.
- [ ] **Format integrity**: Verdict Meter score and "who should skip this" both present — the
      most tempting cut in editing, and the one that does the most trust-building work.
- [ ] **Packaging honesty**: title/thumbnail match what's actually said in the video — no
      curiosity-gap bait that the content doesn't pay off.
- [ ] **Brand voice**: skeptical-but-fair tone, no "as an AI" phrasing, no drift into
      financial/investment-advice framing (see [persona-bible.md](persona-bible.md)).

## Automation risk flags (do not build around these, even if tempted)

- Do not let any Claude node auto-publish or auto-schedule an upload — publish is always a
  human action (see stage 8).
- Do not skip the hands-on trial and voice a script over generic B-roll/stock only — this is
  the single highest-risk shortcut for the inauthentic-content policy.
- Do not reuse one rigid script skeleton verbatim episode to episode — the 3-hook-option
  requirement exists specifically to force variation.
- Do not let the persona drift into financial/investment advice.
- Do not batch-generate multiple episodes' worth of photorealistic Higgsfield footage without
  disclosure-toggling each clip individually.
- Do not auto-cross-post to Shorts/Reels/TikTok — native, per-platform posting outperforms
  reshared links, and each platform needs its own authenticated login.

## Things only you can do

- Create/manage the accounts and API keys: Claude (Anthropic), ElevenLabs, Higgsfield, and
  affiliate program sign-ups for whichever tools you review.
- Set up n8n itself (self-hosted or n8n Cloud) and paste in credentials.
- The hands-on tool trial and screen-recording, every single episode.
- Title/thumbnail final pick, the final human pass before publish, and the
  disclosure-toggle decision.
- Native cross-posting to Shorts/Reels/TikTok.
