# Stream 4: Classink — AI Money Analyst YouTube Operating System

## What this is
A complete, file-based channel operating system for a recurring AI-tool-review series — "The
AI Money Analyst" — running on Kenn's existing channel, **Classink**
([@classinkdigitaledu](https://www.youtube.com/@classinkdigitaledu)). Confirmed live
2026-08-10: **84 subscribers, 2 videos (both Shorts), tagline "Classink | Learn Anything.
Master Everything."** Every file below is built against this real starting point, not a
zero-subscriber or brand-new-channel assumption. See
[01-positioning.md](01-positioning.md) for the full set of flagged assumptions.

## Files, in the order they build on each other
1. [01-positioning.md](01-positioning.md) — channel identity, differentiation vs. 10 named
   competing AI channels, target viewer, the AI Money Analyst persona, content pillars.
2. [02-first-100-videos.md](02-first-100-videos.md) — 100 video ideas mapped to pillars,
   ordered by growth potential.
3. [03-video-engine.md](03-video-engine.md) — hook/title/thumbnail formulas, retention
   structure, compliance-first CTA structure, fill-in-the-blank script template for the Claude
   API step.
4. [04-growth-system.md](04-growth-system.md) — posting cadence, CTR/retention benchmarks by
   channel size, title/thumbnail testing method.
5. [05-production-pipeline.md](05-production-pipeline.md) — the full n8n/Claude/ElevenLabs/
   Higgsfield pipeline, stage by stage, plus the QC checklist.
6. [06-monetization-stages.md](06-monetization-stages.md) — what to activate at each
   subscriber/YPP stage; lead-gen (Classink Consultancy/Vela) primary, affiliate secondary.
7. [07-weekly-calendar.xlsx](07-weekly-calendar.xlsx) — 12-week rolling execution calendar,
   publish dates from 2026-08-13, pillar, stage-owner (automation vs. manual) per episode.
8. [08-analytics-review.md](08-analytics-review.md) — weekly/monthly review template,
   diagnosing losing videos, spotting repeatable winners.

## Supporting files (from an earlier build session, still current)
- [persona-bible.md](persona-bible.md) — full voice/script-writing rules for the AI Money
  Analyst persona (summarized in 01-positioning.md, full detail lives here).
- [example-script-episode-01.md](example-script-episode-01.md) — worked example script
  (Higgsfield review) built to the framework in 03-video-engine.md; matches backlog episode 25.
- `script-ep01` through `script-ep12` — **the full 12-week calendar is scripted**, publishing
  2026-08-13 through 2026-10-29: ChatGPT, Notion AI, Canva Magic Studio, Claude, ChatGPT vs.
  Claude vs. Perplexity, Leonardo AI, the $200/month stack playbook, Copy.ai, "skip AI agent
  hype," Otter.ai, Fathom, and the Otter/Fireflies/Fathom comparison closing the calendar.
  Research and script stages are done for every episode; the hands-on-reaction segment in each
  one is a placeholder waiting on your trial, per design (see "the honest tension" in
  05-production-pipeline.md). At week 12, run the monthly review in
  [08-analytics-review.md](08-analytics-review.md) before scripting weeks 13-24.
  - **Backlog swaps made for the free-tools instruction** (all reversible — say so if you'd
    rather spend the money and keep the original tool): week 6 Midjourney → Leonardo AI
    (Midjourney has no free tier, moved to slot #29); week 8 Jasper AI → Copy.ai (Jasper's only
    "free" option is a card-required trial that auto-bills, moved to slot #47); weeks 10-12
    reordered from a redundant Perplexity-solo/Jasper-paired sequence into a free-tier-testable
    meeting-notes arc (Otter → Fathom → 3-way comparison), with Perplexity solo pushed to slot
    #45, still valid, just not urgent.

## Running on free tools (per Kenn's instruction, 2026-08-10)
ElevenLabs' free tier (10,000 characters/month) and Higgsfield's free tier (10 credits/day,
watermarked) don't sustain weekly long-form output — see the "Running this on free tiers"
section added to [05-production-pipeline.md](05-production-pipeline.md). Current default:
**record your own voice** instead of ElevenLabs, and **build graphics in Canva's free tier**
instead of Higgsfield. n8n runs self-hosted (free), not n8n Cloud. Revisit once
[06-monetization-stages.md](06-monetization-stages.md) revenue justifies paid tiers.
- [n8n-workflow.json](n8n-workflow.json) — importable n8n workflow skeleton, updated to match
  05-production-pipeline.md (three manual triggers, three human gates, never auto-publishes or
  auto-cross-posts).

## Three decisions this build is locked to (don't re-litigate without updating every file above)
1. **Channel**: Classink (@classinkdigitaledu), not a new "AIToolsMoney" channel and not a
   rename — "The AI Money Analyst" is a series identity on top of the existing channel.
2. **Monetization**: lead-gen (Classink Consultancy fit-call / Vela demo) is the primary CTA in
   every episode; affiliate links are real, compliant, and present, but secondary — per Dave
   Nick's "high-ticket automation" framework (a channel that funnels warm leads into a bigger
   offer, not just ad-revenue/affiliate clicks).
3. **YPP path**: 1,000 subscribers + 4,000 public watch hours in 12 months, not 10M Shorts
   views in 90 days — the compliance requirement for a real hands-on trial on every long-form
   episode caps sustainable output below what a 90-day Shorts-virality path would need.

## Three things this whole system is built on
1. **YouTube's actual 2026 policy rules** (researched directly, sources below), not a generic
   "AI content is risky" hand-wave.
2. **A proven script/retention framework**: Hook → Setup → Value → Payoff → CTA, pattern
   interrupt every 60-90 seconds, 3 candidate hooks drafted before committing to one, AI-drafts
   / human-personalizes production split. ([OutlierKit YouTube Script Writing 2026](https://outlierkit.com/resources/youtube-script-writing/), [TubeAI Learn: Script Writing for Retention](https://learn.tubeai.app/blog/youtube-script-writing-retention), [River: How to Script YouTube Videos 2026](https://rivereditor.com/guides/how-to-script-youtube-videos-2026))
3. **Dave Nick's faceless-automation methodology**, per Kenn's instruction to build against a
   named YouTube-automation expert's guideline. ([Ippei: Dave Nick's Automation Systems Review](https://ippei.com/automation-systems/), [Dave Nick on Medium: Mastering YouTube's Algorithm with Faceless Automation](https://medium.com/@davidservices1203/mastering-youtubes-algorithm-with-faceless-automation-techniques-c51c5b013142))
   - **Faceless format as the core technique, not a compliance workaround**: voiceover + real
     screen-recording, no on-camera host or photorealistic avatar — see
     [01-positioning.md](01-positioning.md)'s persona section.
   - **"High-ticket automation"**: the channel is a warm-lead funnel into Classink Consultancy
     (or a Vela demo), with affiliate links as a secondary/incidental revenue line — see
     decision #2 above and the full build-out in
     [06-monetization-stages.md](06-monetization-stages.md).

## Policy rules, translated into build rules
Researched against YouTube's 2026 altered/synthetic content and inauthentic content policies:
([YouTube Blog: disclosing AI-generated content](https://blog.youtube/news-and-events/disclosing-ai-generated-content/), [ytzolo: Altered/Synthetic Content Policy 2026](https://ytzolo.com/blog/youtube-altered-synthetic-content-policy-2026/), [Quasa: Inauthentic Content Buckets 2026](https://quasa.io/media/youtube-inauthentic-content-buckets-explained-in-2026-interview), [AuditSocials: Inauthentic Content Policy 2026](https://www.auditsocials.com/blog/youtube-inauthentic-content-policy-2026-mass-produced-ai-generated-monetization-creators-brands)),
plus current YPP tier requirements ([YouTube Tools Hub: YPP Requirements 2026](https://www.youtubetoolshub.com/blog/youtube-partner-program-requirements-2026)):

1. **Disclosure toggle**: only required when content is realistic enough to be mistaken for a
   real person/place/event. AI voice, AI scripts, and stylized visuals don't require it —
   which is why the persona avoids a photorealistic AI avatar (see 01-positioning.md).
2. **Inauthentic content — three enforcement buckets** (16-18k+ channels suspended in the first
   2026 wave): (a) generic/templated content with minimal variation — the main risk for any
   automated pipeline, directly addressed by the mandatory hands-on-trial step in
   [05-production-pipeline.md](05-production-pipeline.md); (b) manipulative/distressing content
   — not relevant here; (c) AI personas addressing sensitive health/finance/legal/political
   topics — relevant to the "Money" branding, handled by keeping the persona on product/pricing
   reviews, never investment advice (see persona-bible.md).
3. **YPP tiers**: Tier 1 (500 subs, 3 public videos, 3,000 watch hours or 3M Shorts views in 90
   days) unlocks Super Thanks/Memberships/Shopping. Tier 2 (1,000 subs + 4,000 watch hours in
   12 months, or 10M Shorts views in 90 days) unlocks full ad monetization. See
   [06-monetization-stages.md](06-monetization-stages.md) for what to activate at each.

## Things only Kenn can do
- The hands-on tool trial and screen-recording, every episode (see the "honest tension" note
  in [05-production-pipeline.md](05-production-pipeline.md)).
- Edit the channel's About description per the recommendation in
  [01-positioning.md](01-positioning.md).
- Create/manage accounts and API keys: Claude (Anthropic), ElevenLabs, Higgsfield, n8n, and
  affiliate program sign-ups per tool reviewed.
- Final title/thumbnail pick, final human pass, disclosure-toggle decision, and publish —
  every single upload, by design (nothing in this pipeline auto-publishes).
- Native cross-posting to Shorts/Reels/TikTok.
- Staffing the Classink Consultancy fit-calls this whole funnel is built to produce.
