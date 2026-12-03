## Ezekiel Apetu

Senior full-stack engineer in Lagos, Nigeria (remote). I build and run production SaaS that takes real money: payment webhooks that credit exactly once, wallet and ledger systems that stay correct under concurrent requests, subscriptions, and payouts.

**Portfolio and case studies:** [work.ezekielapetu.com](https://work.ezekielapetu.com)

### Products I build and operate

- **[FOKiiS](https://fokiis.com)**: SaaS for photographers. Gallery delivery, bookings, Paystack payments, wallet payouts. Co-founder and technical lead.
- **NOiiRR**: fashion management and payments for ateliers. Flutterwave subaccounts, invoicing, hourly ledger reconciliation.
- **Sermly**: notes app for talks and sermons. Next.js PWA and Flutter, Stripe subscriptions.
- **MailJollof**: self-hosted email engine. Multi-workspace tenancy, SES, signed webhook tracking.

The product code is private. Architecture write-ups are on the [portfolio](https://work.ezekielapetu.com/portfolio).

### Public work

- **[webhook-once](https://github.com/Apetuezekiel/webhook-once)**: verify Paystack and Flutterwave webhooks and process each event exactly once; Redis and Postgres stores, tested with 50 parallel deliveries
- **[Client Handoff](https://profiles.wordpress.org/ezekielapetu/)**: WordPress plugin, live on WordPress.org ([source](https://github.com/Apetuezekiel/handoff-wp))
- **[tiergraph](https://www.npmjs.com/package/tiergraph)**: typed SaaS tier and feature gating, zero runtime dependencies
- **[launchcheck](https://github.com/Apetuezekiel/launchcheck)**: pre-launch QA CLI, 59 checks, exits non-zero to gate CI
- Merged fix in [Twenty CRM](https://github.com/twentyhq/twenty/pull/20630)

### Stack

TypeScript, Next.js, React, Node.js, Python, PostgreSQL, Prisma, Redis, BullMQ · Paystack, Stripe, Flutterwave · Google Cloud, Cloudflare, Vercel · PHP, Laravel, WordPress
