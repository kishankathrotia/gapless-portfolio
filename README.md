<p align="center"><img src="logo.svg" width="140" alt="Gapless app logo"></p>

# Gapless

**An iOS app that helps you move from the career you have to the career you want — free.**

Pick your current role and your target role. Gapless finds the skills in between, matches each one with a free learning resource, and shows real jobs for the target role.

- **Skill gap:** current role → target role → the 5 missing skills, ranked High / Medium / Low, with completed skills sinking to the bottom and progress saved per user. When a relevant verified free certificate exists, Gapless adds a sixth top card: **Gapless Found a Free Certificate**.
- **Resume-aware:** paste a resume and the plan respects what you already know — skills it clearly shows drop out and the next gaps take their place. (Verified live: a Python/Git-heavy resume made both drop out of an IT Support → Software Engineer plan.)
- **Learning resources, in order:** verified free certificate or badge when relevant, MIT OpenCourseWare (when genuinely relevant), Wikipedia, YouTube, Open Library, then Google Skills preferred over Coursera search when it plausibly covers the skill. No invented courses or URLs — certificate links are curated official links checked against provider pages.
- **Jobs:** real listings via Adzuna, through a server-side proxy.
- **Learn sheet:** per-skill deep dive; the AI returns topics only, never URLs, and the server resolves real links.

## Stack

- **iOS:** SwiftUI, Xcode, iOS 17+
- **Backend:** Supabase — Postgres, Auth, RPC, Edge Functions (Deno / TypeScript)
- **Data:** curated career directory + O*NET 31.0
- **AI:** Groq free tier first when configured, OpenRouter fallback, via Edge Functions
- **Jobs:** Adzuna API via server-side proxy
- **Resources:** verified free certificates/badges, MIT OCW, Wikipedia, YouTube, Open Library, Google Skills, Coursera

## How it works

`SkillGapView → skill-path` (directory plan via `get_skill_path`, or an AI plan for roles outside the directory) → resource enrichment with provider rotation and relevance gates → plan cached per user in `skill_gap_cache`. `LearnSkillView → Gemini-OpenRouter-Proxy` for the per-skill Learn sheet. Degree requirements come from the College Scorecard API.

## Security, on purpose

- AI functions require a verified signed-in user token (401 without one); signed-out reads of user tables return empty (RLS verified by live probe).
- Per-user rate limit, 60 requests/hour, on both AI functions.
- No keys in client code or the repo — OpenRouter, YouTube, Adzuna and the service-role key live only in Edge Function secrets. The AI never sees a key and never generates a URL.

## Status

Preparing v1.0 for App Store submission. Current development is on `Gapless_V5`, with designer UI polish, expanded job matching, Google Skills resources, and a verified free-certificate tier.

## Credits

Free-certificate discovery was informed by [PanXProject/awesome-certificates](https://github.com/PanXProject/awesome-certificates), a CC0 community list. Gapless ships a curated subset checked against provider pages rather than scraping the list live.
