# Northstar Career OS

**The SaaS job-search operating system for professionals.**

Northstar Career OS is a multi-tenant SaaS platform that helps job seekers run their
entire search and application process in one workspace — career profile, job discovery,
AI matching, application materials, pipeline tracking, and interview prep — with AI
assistance you control.

![version](https://img.shields.io/badge/version-1.2.0-blue)
![SaaS](https://img.shields.io/badge/platform-SaaS-8A2BE2)

---

## Get started

**[Start free →](https://northstar-customer-web.vercel.app)** — create your workspace
and run your first job search in minutes.

## What you get

- **Discover jobs** across external boards and APIs (JSearch, Adzuna, Jobicy, Remotive)
  and company career pages (Greenhouse, Lever, Ashby — "Career Radar"), plus startup
  hiring signals (YC directory, Hacker News — "Company Radar").
- **Match & save** postings with on-demand AI fit scoring — every score keeps the
  original listing URL and reports freshness honestly.
- **Track applications** through a status pipeline with history, notes, contacts,
  and follow-up reminders.
- **Prepare applications with AI**: posting extraction, tailored resumes, cover
  letters, email drafts, and interview question answers — all produced as drafts you
  review and edit. Nothing is sent without your explicit approval.
- **Manage the process**: inbox synced from Gmail (employer replies matched to your
  applications), schedule synced with Google Calendar, in-app and web-push
  notifications.
- **Interview prep**: question banks, per-company prep plans, and mock interviews
  grounded in your verified profile.

## Plans

| Plan | AI assistant | Job Search Assistant runs / 24h |
|---|---|---|
| **Free** | Off | 0 |
| **Pro** | Included | 3 |
| **Custom** | Included | Custom |

Plans and entitlements are managed per workspace — upgrade or downgrade anytime.

## Platform

Built on **Next.js 16 + TypeScript + Prisma + PostgreSQL 18** with row-level
security (signed RLS workspace context), durable background jobs in PostgreSQL,
hosted on **Vercel** with cron-triggered workers.

Next.js 16 · React 19 · TypeScript · Prisma · PostgreSQL 18 (RLS) · Better Auth ·
Tailwind CSS · Vercel · Playwright

## License

[AGPL-3.0-only](https://www.gnu.org/licenses/agpl-3.0.html)
