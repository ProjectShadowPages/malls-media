# Daily LITE run – Malls Worldwide (since Dec 2026, approved by Lars 02.12.2026)

**Since 13.12.2026 this LITE run is triggered weekly via automation/RUN-lite-week.md (Sunday evening, Mon–Sun). The per-day rules below stay the same.**

Instagram @malls_oftheworld was permanently disabled on 28.11.2026 (see LEARNINGS.md). Lars decided (29.11./02.12.):
keep publishing only on channels outside Meta. Until 12.12.2026: at most 1 item per channel per day.
**From target date 13.12.2026 on (Lars 10.12.2026): same daily amount as Football Clubs and Beers of the World –
1 YouTube Short + on Pinterest and Bluesky each 1 image post + 1 video post = exactly 5 posts per day.**

automation/STOP.md blocks the old full runs (RUN.md, RUN-news.md). It does NOT block this LITE run.
This run follows RUN.md steps 0-9 (research, photo, JSON, build, check, push) with the changes below, and replaces step 10.

## Never
- Never schedule anything on Instagram, Facebook or Threads (no "instagram", "facebook" or "threads" provider).
- No stories, no news, no Threads text posts, nothing beyond the 5 posts below.
- Never link to Instagram. Never like, follow or comment.

## Changes to RUN.md steps 0-9
- Step 0: check the target date for any non-draft youtube/pinterest/bluesky post; if one exists, log "already scheduled" and stop
  (exception: on 13.12.2026 a day that already has the old 3 posts gets only the 2 missing video posts 4 and 5).
- Caption/teasers as in RUN.md. The end slide shows "@malls_oftheworld / Would you visit?" (no platform word).

## Step 10 (LITE) – Metricool (blogId 8252854, Europe/Berlin, autoPublish true, draft false), exactly 5 posts (posts 4 and 5 from target date 13.12.2026 on):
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
4. **Bluesky video** at times.reel + 60 min: blueskyData {"postLanguages":["en"]}, media = the same reel URL,
   text = NEW wording (not a copy of post 2 or 3), max 300 characters INCLUDING the credit line, 1 hashtag.
5. **Pinterest video** at times.reel + 90 min: media = the same reel URL, pinterestData as in 1 but with a NEW pinTitle
   (different angle on the mall, max 100 chars), text = short SEO description (e.g. "<N> seconds on <Mall> in <City>: ...")
   + 3 hashtags + credit. MUSIC (Lars 13.12.2026, after Pinterest muted pins because their audio fingerprinting matched Pixabay tracks): the reel must use ONLY a track from own-music/ (own generated music, no third-party rights) – never music/ (Pixabay). Build the reel with an own-music track (or replace the audio afterwards: copy the video stream, add the own track with fade in 0.6 s / fade out 1.5 s, volume 0.85), never the same track on two consecutive days; then the same file is used on all platforms.
ALT TEXT (Lars 17.12.2026): posts 1, 2, 4 and 5 carry "mediaAltText", one entry per media item, in English, plain and factual, no hashtags:
   post 1 (Pinterest image) = ["Cover slide for <Mall>, <City>, <Country>: photo of <what the photo shows>. Headline: <hook>."];
   post 2 (Bluesky images) = one text per JPEG in the same order (cover as in post 1; each content slide: "<slide heading>. <slide text>");
   posts 4 and 5 (videos) = ["Short video about <Mall>, <City>, <Country>: <hook>. Text slides with facts over a photo of <what the photo shows>."].
   YouTube (post 3) gets none. If Metricool rejects alt text on a video post, schedule that post again without mediaAltText and log it. The independent check also checks that the alt texts match the images.
If one platform fails, still schedule the others and log the error.

## Step 11
Result line in automation/runlog.md: date, mall, "LITE", times, Metricool ids (pinterest/bluesky/youtube/bluesky-video/pinterest-video), check result, OK/ERROR. Push.
