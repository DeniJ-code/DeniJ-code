[← Back to profile](../../README.md)

# Moneyflowr — case study

**Personal finance web app with a phone view and an Android wrapper. My own product, built with an AI coding agent (2026).**

This page has no source code. The product, code and brand are not public, so this page shows what I built and how,
with screenshots of a demo account (made-up data).

*Deutsche Kurzfassung weiter unten.* 🇩🇪

![Landing page](images/landing.png)

## What it does

Moneyflowr shows your whole money picture in one place, in your base currency:

- **Everyday spending**: log an expense in seconds on desktop or phone; type "lunch 12" and it fills in amount, category and name.
- **Budgets** per category and per month, with a warning when a category goes over.
- **Recurring payments** grouped by category, with "paid / skipped" per due date and the last day you can still cancel.
- **Accounts, goals, debts and investments**, all converted at current rates.
- **Analytics**: monthly spending, top categories, income against spending.
- **Company mode** for freelancers: clients, invoices with gap-free numbering, overdue tracking.
- **CSV import** of bank statements (parsed in the browser, the file never leaves it).
- **Push notifications** and an **onboarding tour**.
- **Connect your own AI**: a built-in MCP server so Claude or ChatGPT can read your data and add expenses, with your consent.
- Three languages: German, English, Russian.

![Dashboard](images/web-dashboard.png)

![Phone view: home, expenses, add expense](images/phone.png)

## Architecture

```mermaid
flowchart LR
  B[Browser / PWA] -->|HTTPS| C[Caddy<br/>auto TLS]
  A[Android app<br/>Trusted Web Activity] -->|HTTPS| C
  AI[Claude / ChatGPT<br/>MCP client] -->|OAuth 2.1 + MCP| C
  C --> N[Next.js 16<br/>pages, server actions,<br/>MCP + REST API]
  N -->|internal API,<br/>shared secret| G[Go service<br/>all writes, transactions]
  N -->|reads| P[(PostgreSQL 16)]
  G --> P
  N -.-> X[Stripe · Resend · Web Push ·<br/>Google OAuth · LLM API]
```

- **Next.js 16 + TypeScript** renders the app and owns the reads (Prisma).
- **A Go service** owns every write. I moved the writes over slice by slice (auth, accounts, expenses, invoices, billing …)
  while the app stayed live, until no write was left in Next.
- **PostgreSQL 16**, **Docker Compose** on one VPS, **Caddy** for HTTPS.
- **CI/CD on GitHub Actions**: type check, lint, tests, dependency audit and Go tests on every push; the deploy runs only after
  a green CI and fails loudly if the app or the Go service does not answer its health check afterwards.
- **Android**: a Trusted Web Activity built with Bubblewrap; the signing job runs in a protected environment and never sees
  untrusted code.

## Decisions I am proud of

**Money is never a float.** Amounts travel between services as decimal strings and are computed in SQL `numeric` or Go
`math/big`. Currency conversion reproduces the exact rounding of the TypeScript side, so both services agree to the cent.

**Concurrency is designed, not hoped for.** Every multi-step write is one transaction with explicit row locks in a fixed
order. Examples: invoice numbers without gaps even with parallel requests, a category limit that two tabs cannot overshoot,
a "reset" that never deletes an expense saved in the same second. Many of these have integration tests that fail when
the lock is removed (I checked by mutation).

**Payments are exactly-once.** Stripe webhooks are stored by event id; a redelivery changes nothing. A Pro plan granted
by hand is never taken away by a payment event.

**Security by default.** CSP with nonces, CSRF checks on every API write, sessions that expire after 90 days without use,
rate limits on login and password reset, an SSRF-safe fetcher for OAuth client metadata (checked again on every DNS
answer), and the OAuth 2.1 server for MCP with PKCE, refresh-token rotation and reuse detection.

**Privacy follows the code.** A test fails when a new cookie, browser-storage key, e-mail or third-party service appears
without a matching line in the privacy policy. Account export gives a full copy of your data; account deletion also
cancels the subscription.

**Accessible.** An axe-core check against WCAG 2.2 AA over every page: 0 findings.

![Recurring payments](images/web-recurring.png)

## Quality in numbers

- about 4,600 automated tests on the Next.js side and 540 Go test functions, including integration tests against a real
  PostgreSQL;
- every change through a pull request with green CI;
- automatic daily backups and a watchdog that e-mails on failure and on recovery.

![Analytics](images/web-analytics.png)

## How I worked

Moneyflowr is my own product, from the idea to production. I did not write the code by hand: it was written together
with Claude Code, an AI coding agent. My part was the product itself: what to build and why, the design, the rules the
agent had to follow, reviewing and testing every change, running the server and the legal pages for an EU product.
This is how I learn backend and AI engineering: on a real product with real users.

![Goals](images/web-goals.png)

## Stack

TypeScript, Next.js 16, React, Tailwind CSS, Prisma, Go, PostgreSQL 16, Docker Compose, Caddy, GitHub Actions, Jest,
Playwright, Stripe, Resend, Web Push (VAPID), Model Context Protocol, OAuth 2.1, Android TWA (Bubblewrap).

---

## 🇩🇪 Deutsch

**Web-App für persönliche Finanzen mit Handy-Ansicht und Android-App. Mein eigenes Produkt, gebaut mit einem KI-Coding-Agenten (2026).**
Hier liegt kein Quellcode, nur die Beschreibung mit Bildern eines Demo-Kontos (erfundene Daten).

- **Was:** Ausgaben in Sekunden erfassen, Budgets, Fixkosten mit Kündigungsfristen, Konten, Ziele, Schulden, Investments,
  Auswertungen, Firmenmodus mit Rechnungen, CSV-Import, Push, eigene KI über MCP anbinden. Deutsch, Englisch, Russisch.
- **Wie:** Next.js 16 + TypeScript für die Oberfläche und das Lesen, ein Go-Dienst für jedes Schreiben (im laufenden Betrieb
  Stück für Stück umgezogen), PostgreSQL 16, Docker Compose, Caddy, CI/CD mit GitHub Actions.
- **Worauf ich stolz bin:** Geld nie als Float; Transaktionen mit klaren Sperren (lückenlose Rechnungsnummern); Zahlungen
  genau einmal verbucht; Sicherheit (CSP, CSRF, OAuth 2.1 mit PKCE); Datenschutztext, den Tests gegen den Code prüfen;
  barrierefrei nach WCAG 2.2 AA.
- **Qualität:** rund 4.600 Tests in Next.js, 540 Go-Testfunktionen, tägliche Backups, Watchdog.
- **Arbeitsweise:** Den Code habe ich nicht von Hand geschrieben, sondern mit Claude Code, einem KI-Coding-Agenten.
  Bei mir lagen das Produkt, die Entscheidungen, die Regeln für den Agenten, Review, Tests und der Betrieb.
  So lerne ich Backend- und AI-Engineering: an einem echten Produkt mit echten Nutzern.

---

for.deni.stuff@gmail.com · [Instagram @deni.dev_ai](https://www.instagram.com/deni.dev_ai/) · [moneyflowr.com](https://moneyflowr.com)
