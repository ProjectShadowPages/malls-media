# Daily LITE run – Malls Worldwide (since Dec 2026, approved by Lars 02.12.2026)

**Since 13.12.2026 this LITE run is triggered weekly via automation/RUN-lite-week.md (Sunday evening, Mon–Sun). The per-day rules below stay the same.**

Instagram @malls_oftheworld was permanently disabled on 28.11.2026 (see LEARNINGS.md). Lars decided (29.11./02.12.):
keep publishing only on channels outside Meta, SLOWLY: **at most 1 item per channel per day.**

automation/STOP.md blocks the old full runs (RUN.md, RUN-news.md). It does NOT block this LITE run.
This run follows RUN.md steps 0-9 (research, photo, JSON, build, check, push) with the changes below, and replaces step 10.

## Never
- Never schedule anything on Instagram, Facebook or Threads (no "instagram", "facebook" or "threads" provider).
- No stories, no news, no extra pins, no extra reels, no Threads text posts.
- Never link to Instagram. Never like, follow or comment.

## Changes to RUN.md steps 0-9
- Step 0: check the target date for any non-draft youtube/pinterest/bluesky post; if one exists, log "already scheduled" and stop.
- Caption/teasers as in RUN.md. The end slide shows "@malls_oftheworld / Would you visit?" (no platform word).

## Step 10 (LITE) – Metricool (blogId 8252854, Europe/Berlin, autoPublish true, draft false), exactly 3 posts:
1. **Pinterest** at times.post: media = slide 1 only, pinterestData {"boardId":"Shopping Malls of the World",
   "pinTitle":"<Mall>, <Country>: <hook> (max 100 chars)",
   "pinLink":"https://www.youtube.com/channel/UCnS_N844NXV2uPIgqx8YDbA",
   "pinNewFormat":false,"isAiGenerated":false}, text = SEO description 2-3 sentences (shopping mall, city, country, travel)
   + 3 hashtags + credit if photo.
2. **Bluesky** at times.post + 30 min: blueskyData {"postLanguages":["en"]}, media = max 4 JPEGs (slide 1 + up to 3
   interesting content slides, never slide 7), text max 300 characters INCLUDING the credit line, 1 hashtag.
3. **YouTube Short** at times.reel: media = reel URL, youtubeData {"title":"<Mall>: <hook> #shorts" (max 100 chars),
   "type":"short","privacy":"public","tags":[mall, city, country, "shopping mall", "malls of the world"],
   "category":"TRAVEL_EVENTS","madeForKids":false,"isAiGeneratedContent":false},
   text = 2-3 sentences + one genuine question + credit + "#shoppingmall #<city> #shorts".
If one platform fails, still schedule the others and log the error.

## Step 11
Result line in automation/runlog.md: date, mall, "LITE", times, Metricool ids (pinterest/bluesky/youtube), check result, OK/ERROR. Push.
