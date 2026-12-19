<div align="center">

<img src="https://raw.githubusercontent.com/kishankathrotia/gapless-portfolio/main/logo.svg" alt="Gapless logo" width="72" />

# Kishan Kathrotia

**Founder of Gapless**

[Gapless portfolio](https://github.com/kishankathrotia/gapless-portfolio) ·
[Gapless website](https://gapless.carrd.co/) ·
[LinkedIn](https://www.linkedin.com/in/kishan-kathrotia)

</div>

## Point of view

Useful tools should be clear, honest about their limits, and free to try when the people who need them most may already be under pressure.

I build personal projects around that idea, starting with Gapless.

## Products and proof

### [Gapless](https://github.com/kishankathrotia/gapless-portfolio)

Gapless is a free iOS app for anyone changing careers or starting out. Enter where you are and where you want to be. Gapless finds the missing skills, matches one quality free teaching resource per skill, shows relevant jobs, and helps update your resume when you check skills off.

It is the tool I wished I had during my own job hunt, and my way of helping people how I can.

**Status, December 2026**

- Build 5 submitted for external TestFlight Beta Review on December 18, 2026
- Public TestFlight link pending Apple approval: https://testflight.apple.com/join/cU9TYpEq
- One quality active teaching resource per skill, varied sources across each plan, no generic filler
- Resume panel that unlocks an updated resume after all skills are checked off
- Degree and license badge for roles that require a credential, with credit when a resume already shows it
- Privacy fix so one account never sees another account resume on the same device

**Architecture**

- SwiftUI iOS app with a native design system
- Supabase Postgres, Auth, RPC, and Edge Functions
- Career and skill data informed by the O*NET 31.0 Database
- Learning resources from real provider catalogs and APIs, never generated URLs
- Job search through a server-side Adzuna proxy
- Server-side AI routing with Groq first and OpenRouter fallback

**Resources Gapless calls on**

O*NET, MIT OpenCourseWare, Khan Academy, YouTube, OpenLearn, OpenStax, LibreTexts, Wikibooks, freeCodeCamp, Microsoft Learn, Onshape, Autodesk Fusion, NASA, FAA, SAMHSA, CDC, OSHA, Cisco NetAcad, ACA, HP LIFE, Google Skills, a curated free certificate catalog, Adzuna, and Groq with OpenRouter fallback.

## How I build

- Start with the user problem, then choose the smallest system that solves it well
- Keep secrets and provider keys server-side
- Design for failure with fallbacks, caching, and rate limits
- Prefer clear documentation and decisions another person can maintain
- Ship, measure, and improve instead of polishing forever

## Focus areas

- Career tools
- SwiftUI and Supabase
- Practical AI features with clear fallbacks
- Accessibility and plain-language design
- Public-good technology

## Start a conversation

I am open to connecting with people building career tools and public-good technology.

---

<sub>Gapless includes information from the O*NET 31.0 Database by the U.S. Department of Labor, Employment and Training Administration (USDOL/ETA), used under the CC BY 4.0 license. O*NET is a trademark of USDOL/ETA. Gapless has modified and supplemented some of this information. USDOL/ETA has not approved, endorsed, or tested these modifications.</sub>
