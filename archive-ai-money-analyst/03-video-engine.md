# 03 — Video Engine: The Per-Video Production Template

This is the reusable template every episode runs through — the thing the Claude API script-
draft node in [05-production-pipeline.md](05-production-pipeline.md) is actually filling in.
Persona voice rules live in [persona-bible.md](persona-bible.md); this file is the structural
scaffolding around that voice. Built on Dave Nick's faceless-automation framework (hook variety,
pattern-interrupt pacing, funnel-first CTA — see sourcing in [README.md](README.md)) plus the
Hook→Setup→Value→Payoff→CTA structure already validated in
[example-script-episode-01.md](example-script-episode-01.md).

## Hook, title, and thumbnail formula

Three hook *types* are drafted for every episode — pick the strongest on read-aloud, don't
default to the same type every time (this variety is also a direct defense against the
"generic/templated" inauthentic-content policy bucket, see README.md).

| Hook type | Formula | Example (from ep. 25 draft) |
|---|---|---|
| Bold claim | State the most surprising capability/result first, then immediately question it | "I generated a video with a virtual camera and no camera. Here's whether that's actually useful." |
| Result-first | Lead with a concrete number (users, price, time), then frame the test | "This tool has processed 50 million videos. I spent an afternoon finding out why." |
| Relatable problem | Name the viewer's actual pain point before naming the tool | "If you've ever needed a product video and couldn't afford a shoot, stick around." |

### Long-form (Tool Verdict / Money Math / Business Playbook)

**3 title variants** (pick per episode, don't reuse the same pattern back-to-back):
1. **Verdict-question**: "[Tool] — Is It Actually Worth [Price]?" (matches highest-intent
   search query pattern — see [02-first-100-videos.md](02-first-100-videos.md))
2. **Who-for framing**: "[Tool]: Who Should Actually Pay for This (and Who Shouldn't)"
3. **Money-math framing**: "[Tool] vs [Tool] — Which One Actually Pays for Itself"

**3 thumbnail concepts**:
1. **Verdict Meter close-up**: the 1-5 graphic front and center, tool logo small, face/reaction
   shot in the corner — trains viewers to recognize the format at a glance over time.
2. **Price-vs-outcome split**: left half a crossed-out "expected cost" (e.g. a freelancer day
   rate), right half the tool's actual price — visualizes the money-math premise before they
   click.
3. **Bold text callout on real screen-recording**: a genuine frame from the actual tool UI
   (not stock/generic AI art) with 3-5 words of reaction text overlaid ("Not what I expected").
   This one doubles as an authenticity signal — a real UI frame is harder to mistake for
   templated content than a generic thumbnail template would be.

### Shorts (Weekly Digest / Who Should Skip clips)

**3 title variants**:
1. **Single-number hook**: "[Tool] costs $X. Here's what that actually replaces."
2. **Direct callout**: "Don't buy [Tool] before watching this."
3. **News-first**: "[Tool] just did [X] — here's what it means for your business."

**3 thumbnail concepts**:
1. Verdict Meter score alone, huge, minimal other elements (Shorts thumbnails are seen small —
   one legible element beats a busy composition).
2. A single striking before/after or price comparison frame, cropped tight.
3. Reaction-face + 2-3 word text overlay, same visual language as the long-form thumbnails so a
   viewer recognizes the channel across formats.

## Retention structure

Tuned specifically for AI tool reviews, where the failure mode is "sounds like a spec-sheet
summary" — every beat below exists to prevent that:

1. **Hook (0:00-0:10)** — one of the three types above, always ends on an open loop (a
   question the episode will answer, not a statement).
2. **Setup (0:10-0:30)** — who this is for + what's being tested. Keep this short; a business
   owner clicked because of the hook, not because they need re-selling on the premise.
3. **Value, main body, pattern-interrupt every 60-90 seconds** — this is the core retention
   mechanism per the researched script-writing framework (see README.md sourcing). A pattern
   interrupt is a hard visual cut: from talking-head-style voiceover-over-slides to a live
   screen-recording, from screen-recording to a price/comparison graphic, from graphic to a
   reaction shot. Never let one visual style run more than 90 seconds uninterrupted.
   - Segment: what it actually is (features, positioning) — 60-90s.
   - **[PATTERN INTERRUPT — cut to real hands-on screen-recording]**
   - Segment: real hands-on reaction — the one part that cannot be AI-drafted, must come from
     an actual trial (see [05-production-pipeline.md](05-production-pipeline.md) step 3).
   - **[PATTERN INTERRUPT — cut to price/ROI graphic]**
   - Segment: the money question — convert price into a concrete comparison the viewer already
     has an intuition for ("that's about what you'd pay a freelancer for 2 hours").
4. **Payoff (last 45-60s before CTA)** — Verdict Meter reveal + "who should skip this," always
   in that order. The skip-this beat is the credibility payoff; cutting it in editing to save
   time is the single most tempting and most damaging shortcut — don't.
5. **CTA (15-20s)** — see compliance structure below. Close on the consistent sign-off line.

## CTA structure (compliance-first, lead-gen-primary)

Per the monetization model locked in [01-positioning.md](01-positioning.md) (Classink
Consultancy/Vela lead-gen primary, affiliate secondary — the Dave Nick "high-ticket automation"
reframe), every CTA does double duty in a fixed order:

1. **Primary — consultancy/demo funnel**: "If you're running a business and trying to figure
   out which of these tools are actually worth your time and money — that's what Classink
   Consultancy does. Free 15-minute fit call, link in the description." (Swap in a Vela
   waitlist/demo link when the episode's audience skews toward Vela's specific use case.)
2. **Secondary — affiliate**: "If you just want to try this specific tool yourself, the link's
   also in the description." Never lead with this line; it's explicitly framed as the smaller
   ask after the bigger one.
3. **Compliance line, spoken or on-screen, every episode**: affiliate disclosure ("some links
   below are affiliate links, meaning I may earn a commission at no extra cost to you") — this
   must also appear in the video description in writing per FTC and YouTube requirements, not
   just spoken once and forgotten.
4. **Subscribe ask tied to a concrete promise**, not a bare "like and subscribe": "Next week
   I'm testing [next tool] the same way — no fluff, just whether it pays for itself."

## Fill-in-the-blank script template (for the Claude API script-draft node)

This is the literal structure the n8n pipeline's script-draft prompt should produce — copy this
into the Claude API node's system/user prompt (see `n8n-workflow.json`'s
`claude-script-draft` node, which already implements a version of this):

```
[HOOK — draft all 3 types, mark which one you'd recommend and why]
- Bold claim: ...
- Result-first: ...
- Relatable problem: ...

[SETUP — 15-20s]
Who this is for: {{target_viewer}}
What we're testing: {{tool_name}}, {{one_line_tool_description}}

[VALUE — pattern interrupt every 60-90s]
Segment 1 — What it actually is (60-90s): {{feature_summary_from_research_brief}}
[PATTERN INTERRUPT — cut to screen-recording]
Segment 2 — Real hands-on reaction (90s): {{reaction_1}} / {{reaction_2}} / {{reaction_3}} / {{reaction_4}}
  (these MUST come from an actual trial — never invent this section)
[PATTERN INTERRUPT — cut to price/ROI graphic]
Segment 3 — The money question (60s): {{price}} converts to {{concrete_comparison}}

[PAYOFF — 45-60s]
Verdict Meter: {{verdict_score}}/5 — {{one_sentence_reason}}
Who should skip this: {{specific_skip_callout}}

[CTA — 15-20s]
Primary: "...that's what Classink Consultancy does. Free 15-minute fit call, link in the description."
  (or Vela demo link if {{episode_audience_fits_vela}})
Secondary: "...link's also in the description" — {{affiliate_link_placeholder}}
Disclosure: "Some links below are affiliate links..."
Sign-off: {{consistent_signoff_line}} + "{{next_episode_teaser}}"
```

Fields in `{{double braces}}` are exactly what the n8n workflow's research-brief and
hands-on-reactions nodes need to supply — see
[05-production-pipeline.md](05-production-pipeline.md) for where each one is populated.
