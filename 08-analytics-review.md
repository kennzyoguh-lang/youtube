# 08 — Analytics Review System

## Weekly review (5-10 min, every Monday)
Pull from YouTube Studio (free, native — no third-party analytics tool needed):
- CTR and average % viewed on the most recent upload, against the benchmarks in
  [05-growth-system.md](05-growth-system.md) for the channel's current subscriber tier.
- Where the retention graph actually drops — a cliff in the first 30 seconds is a hook problem
  (fix: tighten the next script's cold-open), a slow bleed across the middle is a pacing problem
  (fix: more pattern interrupts / shorter scene-to-scene beats), a drop right after a specific
  claim is a content/interest problem for that particular sub-topic (fix: deprioritize that
  angle in the backlog, not the whole pillar).
- Log the result in the tracker (below) against which title-skeleton variant and which pillar
  it belongs to.

## Free Google Sheet tracker — columns
`Video # | Title used | Pillar | Title skeleton used | Publish date | CTR | Avg % viewed |
Views @ 7 days | Views @ 28 days | Verdict (winner / neutral / cut) | Notes`

Build this as a plain free Google Sheet — no paid analytics add-on needed, Studio's own numbers
are sufficient input.

## Monthly review (30 min, end of each 4-week block)
- Sort the tracker by CTR and by retention separately — a video can win on one and lose on the
  other, and they point to different fixes (CTR → title/thumbnail; retention → script/pacing).
- Identify which **pillar** (Rise & Fall / Bigger Than You Know / X vs. Y / Why It Failed /
  What It Was Worth) is actually carrying the channel vs. which is dead weight — feed this back
  into [02-first-100-videos.md](02-first-100-videos.md)'s ordering for the next 12-week block,
  same as the "Verdict" and "Winner" logic did in the old build.
- Identify which **title-skeleton variant** (Rise and Fall? / The Decline of...What Happened? /
  Bigger Than You Know / vs.) is winning for *this* channel's actual audience specifically —
  Company Man's proven skeletons are a starting point, not gospel; once there's real data,
  weight the backlog toward what's actually working here.

## Feeding learnings back into production
Every monthly review should produce one concrete change to
[03-generation-pipeline.md](03-generation-pipeline.md)'s topic-selection prompt or
[02-first-100-videos.md](02-first-100-videos.md)'s ordering — not just a note. If nothing
changed as a result of the review, the review didn't do its job.

## Week-12 checkpoint
At the end of the first 12-week calendar
([07-weekly-calendar.xlsx](07-weekly-calendar.xlsx)), run this as a full review before
generating weeks 13-24's backlog — the same principle as the old build: don't plan the next
quarter blind when 12 real data points already exist.
