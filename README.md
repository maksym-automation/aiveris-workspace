# Aiveris: website and internal workspace for an engineering company

Aiveris is a small Kyiv company that installs CCTV, intercoms, smart-home systems, networks and backup power.
I built its public website and the internal workspace the team uses every day. A job starts as a request on the site
and goes through the client card, the site visit and the payments, all the way to after-sales service.

**Live site:** [aiveris.pp.ua](https://aiveris.pp.ua) · in production since August 2026, version 2.0 since October 2026.

> The source code is private because it holds client and pricing logic. This repository is a project overview. Screenshots of the workspace use demo data.
> I can walk you through the code in a call.

![Today screen](docs/screens/today.png)

## The problem

Requests came in through messengers and phone calls. Who promised what, which job is waiting for a quote,
how much the client has already paid: all of that lived in chats and one spreadsheet.
The company wanted a site that brings in proper requests and one place to run the work. Paid SaaS was out,
and so was keeping client data in someone else's CRM.

## What I built

**Public website**
- Service pages for 7 business lines, a project portfolio and a custom map of finished sites (no third-party tiles; coordinates are rounded on the server so no exact address leaks).
- A 4-step request form (home / business) that lands straight in the workspace and pings the team in Telegram.
- Technical SEO: sitemap, canonical URLs, Open Graph, `LocalBusiness` structured data, short links with QR codes.

**Workspace** (closed, 19 sections)
- *Today* screen with requests to answer, overdue tasks and today's visits; a separate mobile view for the field engineer.
- Week calendar for site visits, a kanban board of jobs by stage, the client → site → job relationship with full history.
- Money per job: quote, payments, expenses, actual margin. Only the owner and the accountant see it.
- Equipment catalogue with CSV price import, fixed-price specifications, service subscriptions and warranties.
- Telegram bot for the team: take a request with one tap, a morning summary, attach photos from the site.

| Calendar | Job board | Job card |
|---|---|---|
| ![](docs/screens/calendar.png) | ![](docs/screens/board.png) | ![](docs/screens/job-card.png) |

## How the home page was chosen

Before version 1.0 went live I drew three different home pages on the same real photos and texts, not on lorem ipsum: a cinematic full-screen photo, a floor plan with camera coverage, and an evening in a house told by the clock.

![Three home page concepts](docs/design/v1-home-concepts.png)

Concept A was taken further. I made three variants of it that differ only in where the proof sits (40 finished sites on a map): under the hero, inside the first screen, or as a full map right after it. The approved page takes the first screen from A2 and the proof strip from A1. The map moved to its own page.

![From variants to the approved page](docs/design/v1-home-assembly.png)

## Website 2.0: from mockups to code

For version 2.0 I first redesigned the site as mockups and only then rewrote it. Every screen was drawn at two widths, 1440 and 390, and approved before any code was touched.

![Home page, desktop and mobile](docs/design/home-desktop-mobile.png)

Seven service pages are built on one template. A new business line is a content entry, not a new layout.

![Service page template](docs/design/service-page-template.png)

The request form is a step-by-step dialog: 3 steps for a home, 4 for a business. The last screen repeats what the visitor chose, so the team gets a structured request instead of "call me back".

![Request wizard](docs/design/request-wizard.png)

**Ukrainian typography.** Browsers set Ukrainian text badly by default: one-letter words hang at line ends and quotes come out as straight `"`. On the site, short words are bound with non-breaking spaces, headings use `text-wrap: balance`, and quotes are «guillemets».

![Typography before and after](docs/design/typography.png)

**Wordmark.** Before touching the logo I compared three variants against the current one, at full size and in a phone header, where it actually lives.

![Wordmark variants](docs/design/wordmark.png)

## Architecture

```mermaid
flowchart LR
  V[Visitor] --> CF[Cloudflare Tunnel]
  T[Team: browser / phone] --> CF
  CF --> APP[Next.js app<br/>site + workspace]
  APP --> P[Payload CMS<br/>data, auth, media]
  P --> DB[(SQLite / PostgreSQL)]
  APP --> TG[Telegram Bot API]
  DB -. weekly backup .-> NAS[(NAS)]
```

- One Next.js application (App Router) with Payload CMS as the data and auth layer. The stock admin panel is closed; all work happens in the custom workspace.
- Self-hosted in Docker. The router has no open ports, and all traffic comes in through a Cloudflare Tunnel.
- Images are converted to WebP in several sizes on upload, and GPS metadata is stripped from every photo.

## Access model

Five roles, one source of truth for permissions. An unknown role gets the minimum.

| Role | Sees |
|---|---|
| Owner | everything, team, settings |
| Manager | requests, clients, jobs, prices for quotes |
| Engineer | sites, equipment, job status; no prices at all |
| Accountant | finance, purchasing, margin |
| Marketing | public portfolio and media; no clients, no prices |

Access is checked twice: on the data collections (closes the REST API) and on every screen and API route.
A test matrix of **158 checks** (5 roles × screens and actions) runs before each release.

## Quality and security

- **~260 unit tests** (Vitest) and **65 end-to-end user-flow scenarios**; CI runs lint, type check, tests and build on every push.
- A written threat model with 9 findings. Before the 2.0 release I attacked a copy of the system myself: forms, open redirects, CSRF, forged webhooks, files disguised as images, price leaks in page data. Two real leaks were found and fixed.
- Mandatory two-factor login (TOTP). Client equipment credentials are encrypted, and every view is logged.
- Security headers (CSP, HSTS and others), request rate limiting.
- Weekly database and media backups with an integrity check of the copy itself; restore tested. Every schema change is rehearsed on a copy of the live database first.
- Mobile performance: Lighthouse 73 → 87, page weight 2.5 MB → 0.4 MB.

## Stack

Next.js 16 · React 19 · TypeScript · Tailwind CSS 4 · Payload CMS 3 · SQLite / PostgreSQL · Vitest · GitHub Actions · Docker · Cloudflare Tunnel · Telegram Bot API

## Numbers

| | |
|---|---|
| Timeline | July – October 2026, ~400 commits |
| Data model | 22 collections |
| UI | 40 pages, 39 API routes |
| Tests | ~260 unit, 158 permission checks, 65 flows |

## My role

I did the whole project myself: business process and data model, UX of the workspace, implementation,
deployment, security review and support. Design decisions go into a decision log (60+ entries), along with the alternatives I rejected.
