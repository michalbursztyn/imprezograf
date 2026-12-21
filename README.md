# Imprezograf

**A shared photo album for parties.** Guests scan a QR code on the table, add photos, videos and wishes from their own phone, without installing an app or creating an account, and the host can play everything live on a TV.

**Live:** [imprezograf.pl](https://imprezograf.pl) · **Sample live show (no account needed):** [imprezograf.pl/pokaz/przyklad](https://imprezograf.pl/pokaz/przyklad)

A product for the Polish market (weddings, proms, birthdays, company parties). It went from first commit on 30 October 2026 to real payments (BLIK and card) on 3 December 2026.

> **The source code is private.** This repository is a case study: what the product does, how it is built and how I work. I'm happy to walk through the code, the tests and the architecture in an interview.
>
> Wersja polska: [README.pl.md](README.pl.md)

<p align="center">
  <img src="screenshots/home.png" alt="Imprezograf home page" width="100%">
</p>

| Guest album on a phone | No signal: photos wait and send themselves | Live show on a TV |
| --- | --- | --- |
| <img src="screenshots/guest-album.png" alt="Guest album" width="240"> | <img src="screenshots/offline-queue.png" alt="Offline upload queue" width="240"> | <img src="screenshots/live-show.png" alt="Live show" width="420"> |

| Host panel: photos, wishes, package status | Printable QR cards in the album's colors |
| --- | --- |
| <img src="screenshots/host-panel.png" alt="Host panel" width="460"> | <img src="screenshots/table-card.png" alt="QR table card editor" width="460"> |

## What it does

- **Guests** open the album from a QR code or link and add photos, videos and wishes. It works as a PWA: with no signal, photos wait on the phone and send themselves when the connection is back.
- **The host** gets a panel with every photo, optional moderation (approve before others see it), an optional PIN, a ZIP download with original-quality files and printable QR cards and posters in nine color themes.
- **The live show** plays new photos on a TV or projector as they arrive, with a QR code so more guests can join.
- **A free trial album**, paid packages bought through Stripe Checkout, and an optional yearly archive.

## My role

I'm the solo founder. I own the product, the UX decisions, the architecture decisions, payments, releases and legal compliance (GDPR, Polish consumer law, terms of service, the EU Digital Services Act notice form).

The code is written by AI coding agents (Claude Code and OpenAI Codex) working from my specifications. My job is to make sure what they produce is correct, secure and tested: I write the task specs and the project rules, review the changes, decide what ships and when, and test on real phones. Sensitive changes (database migrations, payments, file uploads) get a second, independent agent review before they are merged.

## In numbers (21 December 2026)

| | |
| --- | --- |
| Time from first commit to live payments | 5 weeks |
| Merged pull requests | 323 |
| TypeScript / React (app) | ~46,000 lines |
| Server functions (Supabase Edge Functions, Deno) | 19 functions, ~9,500 lines |
| PostgreSQL migrations | 113 (~23,000 lines of SQL) |
| Unit tests (Vitest) | 590 |
| End-to-end scenarios (Playwright, Chromium and WebKit) | 416 |
| Database test files (pgTAP) | 99 |
| Customer screens in the screenshot gallery | ~200 (phone and desktop) |

**Load test:** two venues with 150 guests each, everyone joining within one minute, 1,200 photos with originals. Nothing was lost; the album opened in 0.35 s (median) and a new photo reached the live show in about 6 s, on Supabase's free tier.

## Architecture

```mermaid
flowchart LR
  subgraph Browser
    G[Guest phone<br/>PWA, offline queue]
    H[Host panel]
    S[Live show on TV]
  end
  CF[Cloudflare Pages<br/>static app + prerendered pages]
  DB[(Supabase PostgreSQL<br/>Row Level Security, pg_cron)]
  EF[Supabase Edge Functions<br/>Deno]
  R2[(Cloudflare R2<br/>photos and videos)]
  ST[Stripe Checkout<br/>BLIK, card]
  RS[Resend<br/>e-mail]
  W[Cloudflare Worker<br/>external monitor]

  G & H & S --> CF
  G & H & S -->|RPC under RLS| DB
  G & H -->|signed URLs| EF
  G -->|direct upload| R2
  EF --> DB
  EF --> R2
  H -->|checkout| EF --> ST
  ST -->|webhook| EF
  EF --> RS
  DB -->|scheduled jobs| EF
  W --> CF
  W --> DB
```

## Engineering highlights

1. **The server decides.** Package limits, payments and access are enforced in PostgreSQL (Row Level Security on every table) and in Edge Functions, never in the browser. Database tests check the policies.
2. **Offline-first uploads.** Photos are compressed in the browser and queued in IndexedDB; the queue survives closed tabs and lost signal. Tabs of the same album share a Web Lock so a photo is never sent twice, and a retried file keeps its id.
3. **Privacy by default.** GPS location is removed from every photo before upload. Originals are kept for the host's download only, and the JPEG is not re-encoded: only the location tag changes.
4. **Built for the peak of a party.** Load testing found the database as the bottleneck, so confirmations are batched, database writes have short lock and statement timeouts, uploads get a limited number of write slots with a retry hint, and the gallery polls less often when many photos arrive.
5. **Payments you can audit.** Stripe Checkout with a webhook, plus a reconciliation job every 5 minutes for webhooks that never arrived. Sales go to an append-only ledger, and every order records the version of the terms it was bought under.
6. **Safe deploys for a PWA.** A deploy once left some visitors with a blank page: the old service worker still controlled the tab. The fix waits for the new worker before reloading, puts error boundaries around lazy-loaded parts and adds a self-repair script; an end-to-end test now simulates a deploy in the middle of a visit.
7. **Monitoring without paid tools.** Every hour a synthetic guest goes through the whole upload journey in production, in a hidden album. Hourly and daily health checks cover the payment key, e-mail delivery, DNS and slow steps. An external Cloudflare Worker checks that the monitor itself is alive. The database is backed up weekly, encrypted with a key only I hold.
8. **Feature flags instead of staging.** New features ship hidden behind a flag in the database (off, testers only, everyone) and can be switched off instantly without a deploy.

## How I work with AI agents

- **Written rules for the agents** (an `AGENTS.md` file): hard rules such as zero running costs until the first sale, RLS on every table and "the server decides", plus the conventions of the codebase and the decisions behind them.
- **Specs before code.** Larger work starts as a task file with scope, acceptance criteria and what not to touch.
- **Small pull requests, tested before review.** Every change runs type checks, linting, unit tests, Playwright in two browser engines, Deno tests for the functions and pgTAP for the database (GitHub Actions).
- **Review by a second agent** for migrations, payments and uploads, and audit rounds before launch.
- **A screenshot gallery of every customer screen**, regenerated from mocked data, so I can review the look of ~200 screens before anything is merged.

## Tech stack

TypeScript · React · Vite · Tailwind CSS · PWA (Workbox) · Supabase (PostgreSQL, Row Level Security, Auth, Edge Functions on Deno, pg_cron) · Cloudflare Pages, R2 and Workers · Stripe Checkout · Resend · Playwright · Vitest · pgTAP · GitHub Actions

## About me

**Michał Bursztyn**, Computer Engineering student at Wrocław University of Science and Technology (Politechnika Wrocławska). Also on GitHub: [Magazyn PRO](https://github.com/michalbursztyn/magazynpro), a multi-tenant warehouse and production app.

[LinkedIn](https://www.linkedin.com/in/michal-bursztyn/) · [imprezograf.pl](https://imprezograf.pl)

## License

© 2026 Michał Bursztyn. All rights reserved. See [LICENSE](LICENSE).
