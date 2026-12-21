<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=189EFF&height=180&section=header&text=Kishan%20Kathrotia&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Founder%20of%20Gapless%20%7C%20building%20free%20career%20tools&descAlignY=58&descSize=16" alt="Kishan Kathrotia banner" />

<img src="https://raw.githubusercontent.com/kishankathrotia/gapless-portfolio/main/logo.svg" alt="Gapless logo" width="84" />

[![Gapless](https://img.shields.io/badge/Gapless-portfolio-189EFF?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/kishankathrotia/gapless-portfolio)
[![Website](https://img.shields.io/badge/gapless.carrd.co-189EFF?style=for-the-badge&logo=safari&logoColor=white)](https://gapless.carrd.co/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kishan-kathrotia)
[![TestFlight](https://img.shields.io/badge/TestFlight-Recruiting%20testers-189EFF?style=for-the-badge&logo=apple&logoColor=white)](https://testflight.apple.com/join/cU9TYpEq)

![CCDV-F](https://img.shields.io/badge/CCDV--F-Claude%20Certified%20Developer%20Foundations-D97757?style=flat-square&logo=anthropic&logoColor=white)
![SwiftUI](https://img.shields.io/badge/SwiftUI-iOS-189EFF?style=flat-square&logo=swift&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Postgres%20%2B%20Edge%20Functions-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Chicago](https://img.shields.io/badge/Chicago-IL-111111?style=flat-square&logo=googlemaps&logoColor=white)

</div>

## hey, I am Kishan

Useful tools should be clear, honest about their limits, and free to try when the people who need them most may already be under pressure.

I build personal projects around that idea, starting with **Gapless**, the tool I wished I had during my own job hunt and my way of helping people how I can.

## about me

- Chicago based, MBA
- Leads a global team across the US, Canada, India, and the Philippines
- Built Gapless free because a career change should not cost money
- Claude Certified Developer Foundations, CCDV-F, sponsored through Claude Partner Network
- Interested in space, philosophy, nature, exploration, physics, and human achievement
- Thinker

## how I build

I do not code traditionally. My work is program delivery and AI governance. I build through AI-assisted development: I set direction, work with AI coding agents, review the output, test on device, and own the product decisions.

## currently shipping: Gapless

> **A free iOS app that turns a career change into a skill plan.**

Enter where you are and where you want to be. Gapless finds the missing skills, matches **one quality free teaching resource per skill**, shows relevant jobs, and helps update your resume when you check skills off. Audience is anyone, including people with no career yet, students, stay-at-home parents, and unemployed people.

Full detail: [Gapless portfolio](https://github.com/kishankathrotia/gapless-portfolio)

| status | detail |
|---|---|
| TestFlight | Recruiting testers publicly through the public link |
| Public link | https://testflight.apple.com/join/cU9TYpEq |
| Resources | One teaching resource per skill, relevance gate, no repeats across tiers, no generic filler |
| Resume | Attach or paste, skills already on a resume are left off the gap list |
| Certificate | One free certificate where it applies, catalog of 62, counts in progress |
| Badge | Degree and license badge, including specialized roles outside the directory |
| Privacy | Privacy-safe usage counts, no personal data in analytics |

## stack

- **iOS:** SwiftUI, clean white and signature blue `#189EFF`, dark mode G `#0090FF`
- **Backend:** Supabase Postgres, Auth, row-level security, RPC, and Edge Functions
- **Career data:** O*NET 31.0 Database informed skill gaps
- **Jobs:** server-side Adzuna proxy, relevant listings only
- **AI:** Groq first, OpenRouter fallback, server-side only. AI proposes skills, never resource URLs

## resource libraries Gapless calls on

O*NET pinpoints the skills needed between current and target roles. Teaching resources come from quality catalogs and provider libraries, checked by a relevance gate in code:

MIT OpenCourseWare, Khan Academy, YouTube teaching videos, OpenLearn, OpenStax, Wikibooks, freeCodeCamp, Microsoft Learn, Onshape, Autodesk, NASA, FAA, SAMHSA, CDC, OSHA, Cisco NetAcad, ACA, HP LIFE, Google Skills, HubSpot Academy, Semrush Academy, Canva Design School, FEMA, NFPA, UL FSRI, EPA, Esri, QGIS, FDA, USDA FSIS, Alison, AccountingCoach, IRS, Joint Commission, CMS, AHRQ, IHI, Saylor Academy, PAHO, WHO Academy, MathWorks, DentalCare, CareQuest, Great Learning, CFPB, Kaggle Learn, OpenAI Academy, Anthropic Academy, Postman Academy, Databricks, Elements of AI, PMI, DisasterReady, College Scorecard, and musictheory.net, plus a curated free certificate catalog of 62 entries and Adzuna for jobs.

## Gapless AI, resume, and provider disclosure

A saved resume is stored in Supabase. When a plan loads, the app sends the resume, current and target roles, and location to the Gapless server on Supabase. If the career directory or a saved plan covers the request, no resume goes to an AI provider. If the role is unknown or the directory is not enough, the AI plan request sends the roles and the first 8,000 characters of the resume to Groq first, or to OpenRouter if Groq is unavailable. A resume rewrite sends name, email, target role, completed skills, and the first 5,000 characters of the resume to Groq or OpenRouter. With no resume, resume help uses a local template and no AI. Learn resources and Jobs do not receive the resume.

Gapless does not redact a resume before sending it. Remove home address, phone number, and ID numbers before adding one. I cannot verify how long Groq, OpenRouter, or the model providers behind them retain what they receive.

Listed resource providers are not partners of Gapless and do not endorse it. Gapless links out to provider pages and does not copy course content. Free access does not mean free reuse. Provider terms, prices, and availability can change.

Full detail: [Gapless portfolio](https://github.com/kishankathrotia/gapless-portfolio)

## credential

**CCDV-F, Claude Certified Developer Foundations, sponsored through Claude Partner Network**

## focus areas

`career tools` · `SwiftUI + Supabase` · `practical AI with fallbacks` · `accessibility` · `plain-language design` · `public-good tech`

## start a conversation

Open to connecting with people building career tools and public-good technology.

<sub>Gapless includes information from the O*NET 31.0 Database by the U.S. Department of Labor, Employment and Training Administration (USDOL/ETA), used under the CC BY 4.0 license. O*NET is a trademark of USDOL/ETA. Gapless has modified and supplemented some of this information. USDOL/ETA has not approved, endorsed, or tested these modifications.</sub>
