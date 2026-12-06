# Springboard: Sponsor Memo

**Product:** Springboard, an AI set builder that helps new DJs order their songs and pick what to play next.
**Live app:** https://dj-app-6xjr.onrender.com/app/ · **Product Page:** https://building-with-ai-f26.github.io/add437-springboard/ · **Demo video:** https://youtu.be/IT2l3QzoBU0

## Recommendation: Maintain, leaning toward invest

Keep Springboard running and keep expanding its features, but as a personal and passion project first: a tool that helps me and other musicians become better DJs. Don't fund it as a business yet.

- **It solves a real problem for new DJs without a technical music background.** Besides me, the 2–3 DJs I spoke to confirmed it. The hard part is understanding transitions at the level of tempo and key, when you're usually going on gut feel. One tester said its key and BPM data matched her Rekordbox analysis, and another asked whether she could start using it for real.
- **It's surprisingly cheap to run.** The whole project has cost $0.75 in AI calls, and hosting is free. I was surprised at how little it costs, which makes me curious what it would look like at scale (see Costs).
- **The business case isn't proven.** I don't have a revenue plan yet. I'd expect it could work as a subscription product, but to really scale and earn, building it out and then selling or licensing it to a DJ software company (Rekordbox, Serato, djay) is probably the best path. Until then, "maintain" is the honest call.
- **Why lean invest:** if suggestion accuracy keeps improving, it becomes something DJs return to every time they plan a set. That's the signal I'd need before spending more.

## Usage

Numbers from PostHog for the last 30 days (Nov 5 – Dec 5). Traffic started around Nov 15 and peaked at 11 visitors in one day around Dec 1, when I shared the app for testing.

| Metric | PostHog event | Count |
|---|---|---|
| Unique visitors | `$pageview` (unique users) | **33** |
| Workflow starts: created a set | `set_created` | **7** |
| Asked for AI suggestions | `ai_suggest_clicked` | **3** |
| Workflow completions: added an AI suggestion to a set | `ai_song_added` | **2** |
| Completion rate (completions ÷ starts) | | **29%** (2 of 7) |

**Reading the numbers:** 33 people visited, but most only looked around (some came from the class Product Page). 7 built a set, and 2 of those finished the full loop by adding an AI suggestion. The drop from 7 sets to 3 suggestion clicks is the biggest gap: people didn't always find the AI suggestions panel. That points to making suggestions more visible on the set page.

**What the session replays showed:**
- **First-time confusion:** one tester first thought it was an online DJ mixer. It took some tinkering before she understood it was for planning a set. Clearer home-page copy and the "How it works" steps came from this.
- **The core loop works:** testers added their own songs, read the BPM and key, opened AI suggestions, played previews and added picks. Several opened the Camelot wheel and the Keys & BPM guide to learn why songs mix.
- **Feature request:** a play button or YouTube link on every suggested song, so you can hear a song you don't know before adding it. Previews were added for most suggestions.
- **Getting started was the biggest friction point** for most testers: knowing what to do first on a blank set.
- **The workflow gets clunky in longer sets.** After 5 or 6 songs, adding one suggestion at a time makes it slow to build a full set.
- **Earlier replays (Build 3–4)** showed testers stuck when the AI invented songs or returned empty suggestions. That led to the confirm-your-songs step and the suggestion rework.

## Costs

| Item | Cost |
|---|---|
| Build tokens (Claude, my coding agent) | Covered by my Claude Pro plan ($20/month); no extra per-token cost |
| Runtime AI (OpenRouter, GPT-4o-mini) | **$0.75 total** across 197 requests (~$0.004 each) |
| Cost per completed task (a set with an AI suggestion added) | **~$0.10–0.25**: about $0.05 to add and check 10 songs, plus $0.02–0.03 per Suggest click |
| Other APIs (Apple Music, Deezer, YouTube) | $0: free tiers, no keys or free keys |
| Monthly hosting | **$0**: Render free tier (app), GitHub Pages (Product Page), PostHog free tier |
| My hours | About **35.5 hours** total (Build 1: ~9 · Build 2: ~5 · Build 3: 6 · Build 4: ~3.5 · Build 5: ~12) |

**At scale:** 1,000 users building one set a month would cost about $100–250 a month in AI calls, plus about $7 a month for a Render plan that doesn't sleep. Even at that size it stays cheap, which is the most surprising thing I learned about running an AI product.

## Failures and recovery

| What broke | How I diagnosed it | How I recovered |
|---|---|---|
| **GitHub account suspended** mid-build | GitHub's suspension notice | Appealed, moved to a new account, and later transferred the repo to the class organization |
| **App said "couldn't reach AI"** | Render logs showed 401 (expired key) and then "out of credit" | New OpenRouter key stored only in Render's environment, added $10 credit with no auto top-up, $50 hard cap on the key |
| **AI invented songs** that don't exist | Tester replays plus checking songs on Apple Music | Added a confirm-your-songs step: every song is matched against Apple Music, Deezer or YouTube before it's added |
| **Suggestions came back empty or with one song** | Server logs showed the AI's reply getting cut off mid-list | Raised the reply limit, salvaged partial replies, asked for smaller batches, and switched to radio-style suggestions (Deezer radio and related artists) |
| **Suggestions too rigid or off-genre** (pop after disco) | My own testing plus tester feedback | Genre families and tags, looser "Surprise me" mode, and AI picks limited to keys and BPMs that actually mix |
| **"Organize set" showed no songs** for saved sets | Reproduced it with a saved 3-song set; found a script error | Fixed the order the page loads in, re-tested, and redeployed |
| **Key warnings contradicted the Camelot guide** | Tester screenshot (9B → 11B flagged red, but the guide said it fits) | Energy jumps now show as amber with an explanation |

**Rollback:** tested on Dec 5. Render brought back the previous version in 28 seconds.

## Next steps

**Risks**
- **Operational:** the quality of suggestions depends on outside services (Deezer, Apple Music, OpenRouter). If one changes or goes down, suggestions get worse. The best recommendation systems (Spotify, Apple, YouTube) don't offer their algorithms to small apps. The free Render server sleeps, so the first visit is slow.
- **Security:** API keys live only in Render; the AI endpoint is rate-limited (30 per visitor per 10 minutes, 1,000 per day). The remaining risk is someone abusing the free endpoint up to the daily cap. Sets live only in each person's browser, so there's no personal data to leak, but also no backup if a user clears their browser.
- **Cost:** every song check and suggestion is a paid AI call. Costs grow with usage, and adding more AI features (for example, mixing advice) would raise the cost per user.

**Where I'd take it**
- **Accuracy first:** the AI recommendations being accurate and relevant is what everything else depends on.
- **Fit into DJs' current workflows:** import Spotify and Apple Music playlists directly, and connect to Rekordbox. I don't yet know whether these platforms have public APIs or workable alternatives, so this starts with research.
- **A more intuitive interface:** most testers struggled to get started. I'd add first-time hints, such as buttons you hover over to see what each part does.
- **Smoother long sets:** suggest songs in batches, or encourage users to start with a larger list of songs, so building a 20-song set isn't one click at a time.
- **Track what makes it "sticky":** measure which action keeps people coming back: the AI recommender, bridging songs, or the warnings when a key or tempo change is too big.
- **More DJ use cases:** go beyond transitions to remixes and mashups (for example, the vocals of one song over the backing track of another). I do this by hand today and don't yet know how to build a tool for it.

**30-day plan**
1. **Week 1, accuracy and cost:** cache song details so the same song is only looked up once (lower cost, more consistent BPM and key), and track how often users add vs. skip a suggestion as an accuracy score.
2. **Week 2, getting started:** first-time hints, a clearer first screen so new users know it's a planner, not a mixer, and a play button or YouTube link on every suggestion.
3. **Week 3, longer sets and stickiness:** batch suggestions (for example, "fill the next 5 songs"), and PostHog tracking for which feature people come back to.
4. **Week 4, test and decide:** recruit 10 new DJs (a DJ course or club), watch replays, and research playlist and Rekordbox imports. If most testers come back for a second set and the add rate stays above 50%, move to "invest" and test a small subscription. If not, keep it as a free tool.

**What I learned:** building with AI made everything much easier, but easy doesn't automatically mean a good product. UI and UX are a good example: an agent will build whatever you ask for, and if you aren't fluent in app or web design and don't prompt for it, the interface can end up hard to use without you noticing. The upside of it being easy is that you can tinker and apply changes right away, which is how most of my fixes happened. In the end, the real limits are the quality of the AI recommendations and how intuitive the product is, not the code.
