<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=189EFF&height=180&section=header&text=Gapless&fontSize=54&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=career%20change%20%E2%86%92%20skill%20plan&descAlignY=60&descSize=18" alt="Gapless banner" />

<img src="logo.svg" width="120" alt="Gapless app logo" />

### A free iOS app that turns a career change into a skill plan.

[![TestFlight](https://img.shields.io/badge/TestFlight-Build%205%20in%20Beta%20Review-189EFF?style=for-the-badge&logo=apple&logoColor=white)](https://testflight.apple.com/join/cU9TYpEq)
[![Website](https://img.shields.io/badge/gapless.carrd.co-189EFF?style=for-the-badge&logo=safari&logoColor=white)](https://gapless.carrd.co/)
[![Privacy](https://img.shields.io/badge/Privacy%20Policy-read-111111?style=for-the-badge)](https://gapless-privacy.carrd.co/)
[![Free](https://img.shields.io/badge/free-for%20everyone-189EFF?style=for-the-badge)](https://gapless.carrd.co/)

![SwiftUI](https://img.shields.io/badge/SwiftUI-iOS-189EFF?style=flat-square&logo=swift&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-backend-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![O*NET](https://img.shields.io/badge/O*NET%2031.0-career%20data-189EFF?style=flat-square)
![CCDV-F](https://img.shields.io/badge/Built%20by%20a%20CCDV--F-Claude%20Certified%20Developer%20Foundations-D97757?style=flat-square&logo=anthropic&logoColor=white)

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&duration=2600&pause=900&color=189EFF&center=true&vCenter=true&width=640&lines=current+role+%E2%86%92+target+role;missing+skills%2C+ranked;one+quality+free+resource+per+skill;check+it+off%2C+update+your+resume" alt="Typing intro" />

</div>

Gapless is for **anyone** changing careers or starting out, including students, stay-at-home parents returning to work, and people between jobs. Enter your current role and your target role. Gapless finds the skills in between, matches one quality free teaching resource per skill, shows relevant jobs, and helps update your resume.

It is the tool I wished I had during my own job hunt, and my way of helping people how I can.


## how Gapless was built

Gapless was built through AI-assisted development. I do not code traditionally. My background is program delivery and AI governance, so I direct AI coding agents, review their work, test every build, and own product, privacy, and quality decisions.

## 📱 status

| | |
|---|---|
| **Build 5** | Submitted for external TestFlight Beta Review on December 18, 2026 |
| **Public link** | Pending Apple approval: https://testflight.apple.com/join/cU9TYpEq |
| **Price** | Free |

## ✨ what it does

- **🎯 Skill gap:** current role to target role, missing skills ranked High, Medium, and Low. Checking a skill off completes it, sinks it to the bottom, and updates progress.
- **🎓 One quality resource per skill:** one active teaching resource that teaches the skill in the target role context. Sources vary across a plan. No generic filler, no search pages, no invented courses or URLs.
- **🏅 Free certificates:** when a verified free certificate matches the top skill gap, Gapless surfaces it as its own card.
- **🎖️ Degree and license badge:** roles that require a degree, license, or accredited certificate say so clearly, with the specific credential named. If a resume already shows the credential, the badge gives credit instead.
- **📄 Resume panel:** add or update a resume at the bottom of the Skills page. Check off every skill to unlock a generated updated resume you can copy into a document. Bracketed items are notes for the resume owner to replace.
- **🧠 Resume-aware plans:** paste a resume and the plan respects skills and credentials it clearly shows. The same current and target roles give everyone the same plan unless a resume shows a difference is needed.
- **💼 Jobs:** relevant listings only, through a server-side Adzuna proxy. No results is fine. Irrelevant results are not.
- **🔒 Privacy:** local plans, progress, and resumes are scoped per account. A new account on the same device never sees another account resume.

## 📚 resources Gapless calls on

Gapless matches skills to real teaching resources from trusted catalogs and APIs:

| type | sources |
|---|---|
| 🗂️ Career data | O*NET 31.0 Database |
| 🎓 Courses and lessons | MIT OpenCourseWare, Khan Academy, OpenLearn, freeCodeCamp, Microsoft Learn, Cisco NetAcad, HP LIFE, Google Skills |
| ▶️ Video teaching | YouTube, matched to the skill and target role |
| 📖 Open textbooks | OpenStax, LibreTexts, Wikibooks |
| 🛠️ Engineering and design | Onshape, Autodesk Fusion, NASA, FAA |
| 🩺 Health and safety | SAMHSA, CDC, OSHA, ACA |
| 🏅 Certificates | Curated catalog of verified free certificates and badges |
| 💼 Jobs | Adzuna, through a server-side proxy |
| 🤖 AI | Groq first, OpenRouter fallback, through Supabase Edge Functions. The AI never generates resource URLs. |

## 🧰 stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=swift,supabase,postgres,typescript,deno,github,xcode&theme=light" alt="Tech stack icons" />
</p>

- **iOS:** SwiftUI, Xcode
- **Backend:** Supabase Postgres, Auth, RPC, and Edge Functions in Deno and TypeScript
- **Data:** curated career directory plus O*NET 31.0
- **Design:** clean white, signature blue `#189EFF`, capital G logo
- **Builder credential:** CCDV-F, Claude Certified Developer Foundations, sponsored through Claude Partner Network

## 🔐 security, on purpose

- No keys in client code or in this repo. Provider keys live only in Supabase Edge Function secrets.
- AI functions require a verified signed-in user. Signed-out reads of user tables return empty.
- Per-user and per-IP rate limits on AI and jobs functions.
- Typed user text is treated as data, not commands, with code-level guardrails around the model.
- This portfolio repo contains no private app code, keys, or project references.

## 🙏 credits

Free certificate discovery was informed by [PanXProject/awesome-certificates](https://github.com/PanXProject/awesome-certificates), a CC0 community list. Gapless ships a curated subset checked against provider pages.

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=189EFF&height=90&section=footer" alt="Footer wave" />

**Gapless. The job you want is closer than you think.**

</div>

<sub>Gapless includes information from the O*NET 31.0 Database by the U.S. Department of Labor, Employment and Training Administration (USDOL/ETA), used under the CC BY 4.0 license. O*NET is a trademark of USDOL/ETA. Gapless has modified and supplemented some of this information. USDOL/ETA has not approved, endorsed, or tested these modifications.</sub>
