# Springboard: Sponsor Memo

AI set builder that helps new DJs order songs and pick what to play next. [Live app](https://dj-app-6xjr.onrender.com/app/) · [Product Page](https://building-with-ai-f26.github.io/add437-springboard/) · [Demo video](https://youtu.be/IT2l3QzoBU0)

## Recommendation: Maintain, leaning invest

Keep it running and keep expanding it, as a passion project that helps me and other musicians become better DJs. It solves a real problem for new DJs without a technical music background: besides me, the 2–3 DJs I spoke to confirmed that the hard part is understanding transitions by tempo and key, when you usually go on gut feel. One said it matched her Rekordbox analysis. It's also surprisingly cheap to run. I don't have a revenue plan yet; it could be a subscription, but selling or licensing it to DJ software (Rekordbox, Serato) is likely the best way to scale.

## Usage (PostHog, Nov 5 – Dec 5)

**33** unique visitors → **7** created a set (start) → **3** clicked Suggest → **2** added an AI song (completion): **29%** completion. The biggest drop is between building a set and asking for suggestions. **Replays showed:** testers struggled most with getting started (one thought it was an online mixer); the core loop works (songs added, previews played, Camelot guide opened); building gets clunky after 5–6 songs; one tester asked for a play button or link on every suggestion.

## Costs

**Build:** covered by my Claude Pro plan ($20/month). **Runtime AI:** $0.75 total over 197 requests (~$0.004 each). **Per completed task** (a set with an AI song added): ~$0.10–0.25. **Hosting:** $0 (Render free tier, GitHub Pages, PostHog free). **Hours:** ~35.5 across five builds. **At 1,000 users/month:** ~$100–250 in AI plus ~$7 for always-on hosting.

## Failures and recovery

- **GitHub account suspended:** appealed, moved to a new account, transferred the repo to the class organization.
- **"Couldn't reach AI":** Render logs showed an expired key, then no credit. New key stored only in Render, $10 credit, $50 hard cap.
- **AI invented songs:** seen in replays. Added a step that confirms every song on Apple Music, Deezer or YouTube.
- **Empty or rigid suggestions:** logs showed AI replies cut off. Smaller batches, salvaged partial replies, radio-style picks from Deezer, genre tags.
- **Rollback** tested Dec 5: previous version live in 28 seconds.

## Next steps

**Risks.** *Operational:* suggestion quality depends on outside services, and the best algorithms (Spotify, Apple, YouTube) aren't open to small apps. *Security:* keys are server-only and rate-limited (30 per visitor per 10 min, 1,000 per day); sets live only in each browser. *Cost:* every check and suggestion is a paid AI call, so more AI features raise cost per user.

**30-day plan.** **Week 1:** improve accuracy; cache song details and track add vs. skip as an accuracy score. **Week 2:** first-time hover hints and a play link on every suggestion. **Week 3:** batch suggestions for longer sets; track what makes it "sticky" (recommender, bridges or warnings). **Week 4:** test with 10 new DJs and research Spotify, Apple Music and Rekordbox imports. Later: remixes and mashups.

**What I learned.** AI makes building easy, but easy doesn't mean good. UI and UX need real design thinking that prompting alone can miss. The speed lets you tinker and fix things right away; the real limits are recommendation quality and how intuitive the product is.
