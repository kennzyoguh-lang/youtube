# 04 — Growth System: Algorithm and Growth Strategy

## Starting point (re-check before trusting anything below)
@classinkdigitaledu had **84 subscribers and 2 videos (both Shorts)** as of 2026-08-10. Both
benchmark tiers below start counting from here, not from zero.

## Posting cadence and format mix

**1 long-form video/week, plus 2-3 Shorts/week once the long-form pipeline is stable.**

Why this cadence and not more:
- The compliance constraint in [05-production-pipeline.md](05-production-pipeline.md) — every
  long-form episode needs a real hands-on tool trial, which cannot be automated away without
  recreating the exact "generic/templated" policy risk this whole system is built to avoid —
  caps realistic sustainable output at roughly 1-2 hours of your time per episode (trial +
  script edit + final pass). 1/week is sustainable against your 40 hrs/week DE+Vela commitment;
  more than that turns this into a second job, not a background asset.
- **Shorts are the lower-effort top-of-funnel lever**, per Dave Nick's faceless-automation
  approach: 2-3 clips cut from the same long-form screen-recording + voiceover (a striking
  reaction, a specific price comparison, the Verdict Meter reveal) cost near-zero *additional*
  scripting time — they're a repurposing step, not a new production cycle. Add these only
  after the long-form pipeline is running smoothly; don't let Shorts double week-one's time
  budget. ([Ippei: Dave Nick's Automation Systems Review](https://ippei.com/automation-systems/))
- This cadence is why the **1,000 subs + 4,000 watch hours** YPP path was selected over 10M
  Shorts views in 90 days in [01-positioning.md](01-positioning.md) — a 90-day viral-Shorts
  target needs either paid promotion or a much higher Shorts-posting velocity than a solo,
  compliance-constrained pipeline can sustainably produce.

## Benchmarks by channel size

**Important caveat**: YouTube does not publish official CTR/retention benchmarks by subscriber
count — the ranges below are industry-consensus heuristics from creator-economy sources, useful
as rough calibration, not hard targets. Your own channel's baseline (once you have 5-10 videos
of real data) is a better benchmark than these ranges. Re-pull current figures from a source
like vidIQ or TubeBuddy before treating these as current if this file is more than a few months
old.

| Channel size | Target CTR (impressions → clicks) | Target avg. view duration (retention) | What to prioritize |
|---|---|---|---|
| 0-500 subs (current stage) | 4-6% — new/small channels often see inflated CTR from subscriber/notification traffic; don't over-read early numbers | 40%+ on long-form | **Packaging** (title/thumbnail) and the first 15 seconds — the algorithm has almost no data on you yet, so it's testing your packaging against a cold audience every single upload |
| 500-1,000 subs (Tier 1 YPP milestone) | 5-7% | 45%+ | Consistency of the recurring format (Verdict Meter, sign-off) — this is when a channel starts getting suggested-video traffic based on topic clustering, so topical consistency (see [01-positioning.md](01-positioning.md) description-edit note) starts mattering more |
| 1,000-10,000 subs (Tier 2 YPP threshold) | 6-8% | 45-50%+ | Session time — getting a viewer to watch a second video in the same sitting (playlists, strong end-screens) starts driving meaningfully more suggested-video reach |
| 10,000+ subs | 6-10%+ | 50%+ | Series/franchise strength — this is where the Business Playbook pillar's lead-gen value compounds, since a larger audience means a higher absolute number of qualified consultancy leads per episode |

## Testing method for a solo, automation-heavy operation

You have no team to run manual A/B tests, so lean on tools that test *for* you:

1. **YouTube Studio's native thumbnail A/B testing** (available once eligible) — upload up to 3
   thumbnail variants per video, YouTube auto-rotates and reports a winner. This is the
   lowest-effort testing lever available and fits the "low-touch" requirement directly: set it
   once per upload, check the result days later.
2. **Pre-commit the title/thumbnail decision using the 3-variant formulas in
   [03-video-engine.md](03-video-engine.md)** before any Higgsfield/editing time is spent —
   read all 3 titles aloud, pick the one that creates the most urgency to click without
   overclaiming, and only then produce the matching thumbnail concepts. Cheaper to iterate on
   text than on rendered footage.
3. **Track a simple 3-column log per episode** (title used, CTR after 48h, retention after
   48h) in [08-analytics-review.md](08-analytics-review.md)'s weekly review — over 10-15
   episodes this becomes your own channel-specific benchmark, more reliable than any generic
   industry range above.
4. **Once past 500 subs**, YouTube's Community tab becomes available — a fast, free way to
   test a title/thumbnail concept as a poll before committing production time to it, without
   needing a live A/B split.

Do not hand title/thumbnail selection fully to the Claude API step — packaging is the highest-
leverage, lowest-cost-to-iterate part of the pipeline, and is exactly the kind of judgment call
that benefits from your 30 seconds of attention even in an otherwise automation-heavy system.
