<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=189EFF&height=180&section=header&text=Gapless&fontSize=54&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=career%20change%20%E2%86%92%20skill%20plan&descAlignY=60&descSize=18" alt="Gapless banner" />

<img src="logo.svg" width="120" alt="Gapless app logo" />

### A free iOS app that turns a career change into a skill plan.

[![TestFlight](https://img.shields.io/badge/TestFlight-Recruiting%20testers-189EFF?style=for-the-badge&logo=apple&logoColor=white)](https://testflight.apple.com/join/cU9TYpEq)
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


## How Gapless was built

Gapless was built through AI-assisted development. I do not code traditionally. My background is program delivery and AI governance, so I direct AI coding agents, review their work, test every build, and own product, privacy, and quality decisions.

## Status

| | |
|---|---|
| **TestFlight** | Recruiting testers publicly. Anyone can join through the public link below |
| **Public link** | https://testflight.apple.com/join/cU9TYpEq |
| **Price** | Free |

## What it does

- **Skill gap:** current role to target role, missing skills ranked High, Medium, and Low. Checking a skill off completes it, sinks it to the bottom, and updates progress.
- **One quality resource per skill:** one active teaching resource that teaches the skill in the target role context. Sources vary across a plan. No generic filler, no search pages, no invented courses or URLs.
- **Free certificates:** a catalog of 62 free certificates, badges, statements, and awards. When one matches the top skill gap and the target field, Gapless surfaces it as its own card and counts it in progress. Statements are labeled as statements, not certificates.
- **Degree and license badge:** roles that require a degree, license, or accredited certificate say so clearly, with the specific credential named. If a resume already shows the credential, the badge gives credit instead.
- **Resume panel:** add or update a resume at the bottom of the Skills page. Check off every skill to unlock a generated updated resume you can copy into a document. Bracketed items are notes for the resume owner to replace.
- **Resume-aware plans:** attach a PDF, Word, text, or RTF resume file, or paste the text. A skill clearly shown on the resume is treated as already obtained, left off the gap list, and replaced by the next real gap so the plan still has 5 skills. Mentions without clear evidence do not count. If fewer than 5 real gaps exist, Gapless says so instead of adding filler.
- **Relevance gate:** every resource is scored in code against the skill and target role. Generic filler is blocked, no resource repeats within a plan across any tier, and each card has one link. No relevant link is better than a wrong one.
- **Privacy-safe usage counts:** aggregate event counts only, such as plan viewed and skill checked. No names, emails, role text, or resume text in analytics. Apple MetricKit diagnostics stay on device.
- **Jobs:** relevant listings only, through a server-side Adzuna proxy. No results is fine. Irrelevant results are not.
- **Privacy:** local plans, progress, and resumes are scoped per account. A new account on the same device never sees another account resume.

## AI and resume disclosure, in plain terms

- A saved resume is stored in Supabase.
- When a plan loads, the app sends the resume, the current and target roles, and location to the Gapless server on Supabase.
- If the career directory or a saved plan covers the request, no resume is sent to an AI provider.
- If the role is unknown or the directory does not have enough to build the plan, the AI plan request sends the roles and the first 8,000 characters of the resume to Groq first. If Groq is unavailable, it goes to OpenRouter instead.
- A resume rewrite sends name, email, target role, completed skills, and the first 5,000 characters of the resume to Groq or OpenRouter.
- With no resume saved, resume help uses a local template and no AI.
- Learn resources and Jobs do not receive the resume.
- Gapless does not redact a resume before sending it. Remove home address, phone number, ID numbers, and anything else you do not want sent before adding a resume.
- I cannot verify how long Groq, OpenRouter, or the model providers behind them retain what they receive.

## Resource libraries and sources Gapless calls on

Gapless does not invent courses or URLs. The AI proposes skills only. Resources come from the mapped catalogs below, a gated YouTube teaching-video lookup, and a curated certificate catalog checked against provider pages. Every link must pass a relevance gate in code for that skill and target role.

| Type | Sources actually used |
|---|---|
| Career data | O*NET 31.0 Database, curated career directory |
| Courses and lessons | MIT OpenCourseWare, Khan Academy, OpenLearn (The Open University), freeCodeCamp, Microsoft Learn, Cisco Networking Academy, HP LIFE, Google Skills, Kaggle Learn, Saylor Academy |
| Marketing and business | HubSpot Academy, Semrush Academy, Canva Design School, Alison, Great Learning, AccountingCoach |
| Video teaching | YouTube, relevance gated on title, description, skill keywords, and target role. Target mention alone never passes |
| Open textbooks | OpenStax, Wikibooks |
| Engineering and design | Onshape, Autodesk Learn (Civil 3D and Fusion), MathWorks MATLAB Academy, NASA, FAA |
| Mapping and environment | Esri, QGIS, EPA |
| Health and safety | CDC, SAMHSA, OSHA, American Counseling Association (ACA), AHRQ PSNet, IHI Open School, Joint Commission, CMS, DentalCare, CareQuest |
| Emergency and fire | FEMA, NFPA, UL Fire Safety Research Institute (UL FSRI) |
| Food safety | FDA, USDA Food Safety and Inspection Service (FSIS) |
| Money and tax | IRS, Consumer Financial Protection Bureau (CFPB) |
| Psychology and global health | Saylor Academy, PAHO Virtual Campus, WHO Academy |
| AI and data certificates | OpenAI Academy, Anthropic Academy, Postman Academy, Databricks, University of Helsinki Elements of AI, PMI Kickoff, DisasterReady |
| Education | Google for Education, OpenLearn, College Scorecard, GED Testing Service |
| Music | musictheory.net |
| Certificates | Curated catalog of 62 free certificates, badges, statements, and awards, field gated and honestly labeled |
| Jobs | Adzuna, through a server-side proxy, relevant listings only |
| AI | Groq first, OpenRouter fallback, through Supabase Edge Functions. The AI never generates resource URLs |

### No affiliation with listed providers

The providers listed above are not partners of Gapless and do not endorse Gapless. Gapless links out to provider pages. It does not copy or host their course content. Free access to a resource does not mean free reuse of it, so check the provider terms before reusing anything. Provider terms, prices, and availability can change.

## Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=swift,supabase,postgres,typescript,deno,github,xcode&theme=light" alt="Tech stack icons" />
</p>

- **iOS:** SwiftUI, Xcode
- **Backend:** Supabase Postgres, Auth, RPC, and Edge Functions in Deno and TypeScript
- **Data:** curated career directory plus O*NET 31.0
- **Design:** clean white, signature blue `#189EFF` in light mode, deep saturated blue `#0090FF` for the G in dark mode, capital G clipped to transparency with no white square or circle
- **Builder credential:** CCDV-F, Claude Certified Developer Foundations, sponsored through Claude Partner Network

## Security, on purpose

- No keys in client code or in this repo. Provider keys live only in Supabase Edge Function secrets.
- AI functions require a verified signed-in user. Signed-out reads of user tables return empty.
- Per-user and per-IP rate limits on AI and jobs functions.
- Typed user text is treated as data, not commands, with code-level guardrails around the model.
- This portfolio repo contains no private app code, keys, or project references.

## Credits

Free certificate discovery was informed by [PanXProject/awesome-certificates](https://github.com/PanXProject/awesome-certificates), a CC0 community list. Gapless ships a curated subset checked against provider pages.

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=189EFF&height=90&section=footer" alt="Footer wave" />

**Gapless. The job you want is closer than you think.**

</div>

<sub>Gapless includes information from the O*NET 31.0 Database by the U.S. Department of Labor, Employment and Training Administration (USDOL/ETA), used under the CC BY 4.0 license. O*NET is a trademark of USDOL/ETA. Gapless has modified and supplemented some of this information. USDOL/ETA has not approved, endorsed, or tested these modifications.</sub>
