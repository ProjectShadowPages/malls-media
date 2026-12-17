# Weekly LITE run – Malls Worldwide (approved by Lars 07.12.2026)

Runs every Sunday evening and schedules the 7 days Monday–Sunday of the coming week.
Per day exactly the same as automation/RUN-lite.md: 1 new mall, 5 posts (YouTube Short, Pinterest image pin, Bluesky image post,
Bluesky video, Pinterest video) – same daily amount as Football Clubs and Beers of the World (Lars 10.12.2026).
Nothing on Instagram, Facebook or Threads. STOP.md does not block this run (it blocks only the old full runs).

## Steps
1. Target dates = the 7 dates Monday..Sunday after today (Europe/Berlin).
1b. Learn from the numbers (Lars 17.12.2026), once per week before the first date: getAnalyticsDataByMetrics for brandId 8252854, from = today minus 28 days, to = today, one call per network (never mix networks in one call):
   - YouTube: YTVP02, YTVP17, YTVP06, YTVP08, YTVP12 (published, title, views, avg view duration, shares)
   - Pinterest: PIPO02, PIPO03, PIPO08, PIPO09, PIPO10, PIPO12 (date, title, impressions, saves, pin clicks, video views)
   - Bluesky: BKPO02, BKPO03, BKPO07, BKPO08, BKPO09, BKPO10 (date, text, type, likes, replies, reposts)
   Compare only posts that are at least 3 days old: top 3 and bottom 3 per network. Look for patterns in mall type, region, hook style (number, record, question, "first"), title wording, reel length and posting day. Append a dated section with 3–5 short findings to automation/learnings-numbers.md (create it if missing; keep it under about 60 lines by condensing older sections). Give these findings to every sub-agent of step 2 and use them when picking malls and writing hooks, titles and texts. The rules in RUN-lite.md always win over findings. Do not change the posting times on your own; only suggest a time change to Lars if at least 4 weeks of data clearly point to it. With little data treat findings as hints, not rules. If analytics are empty or fail, write that in learnings-numbers.md and continue.
2. For each target date in order, follow RUN-lite.md completely (step 0 duplicate check, research, photo, JSON,
   build, independent check by a separate sub-agent, push, Metricool step 10 LITE, runlog line).
   To keep your own context small, you may hand each date to ONE sub-agent with the full RUN-lite.md instructions
   and the date; run the dates one after another (never in parallel – malls-list.json must be updated before the
   next mall is picked, so no mall is used twice in the week).
3. Vary the week: different continents/countries and mall types; at most 2 malls from the same country per week.
4. After all 7 dates: build a weekly overview image media/week-<monday-date>.jpg (for each day: slide 1 small with
   date and mall name underneath, 7 tiles in one image) and a short list automation/week-<monday-date>.md
   (date, mall, city/country, hook, times and Metricool ids of all 5 posts) plus the main findings from step 1b. Commit and push.
5. If one date fails twice, skip only that date, log it, and continue with the next date.
