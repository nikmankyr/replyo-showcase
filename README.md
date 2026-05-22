# Replyo

**AI-powered guest-communication SaaS for vacation rentals.**
Replyo connects to a host's Airbnb, Booking.com, WhatsApp, Messenger, and website chat widget — and handles guest messages automatically, or drafts replies for the host to approve.

🌐 **Live:** [replyo.gr](https://replyo.gr)

> Source is in a private repository. This page is a public overview for portfolio and discussion. Reach out at [nikmankyr@gmail.com](mailto:nikmankyr@gmail.com) for a code walkthrough.

---

## The problem

Vacation-rental hosts answer the same 30 questions every day across 5 different inboxes. *"What time is check-in?" "Is there parking?" "Can I leave my bags after checkout?"* — multiplied by every guest, every channel, every property. The OTAs (Airbnb, Booking.com) won't let you forward messages to anywhere useful. Existing PMS tools either don't reply at all or reply badly.

## The solution

One inbox. AI that has actually read the host's property manual. Three modes per property — full Auto, Suggest-and-approve, or Off — so the host stays in control. Sentiment escalation, custom keyword routing, after-hours handling, multi-property support. Built as a real multi-tenant SaaS, not a chatbot demo.

## Features

### Inbox
- **5-channel** — Airbnb (email inbound), Booking.com (email inbound), WhatsApp Cloud API, Messenger, embeddable chat widget
- **Multi-property** — one account, multiple properties, each with independent settings
- **Reply from dashboard** — including outbound WhatsApp from inside Replyo (no app-switching)

### AI control
- **Three modes per property** — Auto (AI replies immediately), Suggest (drafts for host approval), Off (manual only)
- **After-hours scheduling** — set operating hours per property; outside hours the AI can auto-reply, hold drafts silently, or notify the host
- **Sentiment escalation** — flags negative or urgent messages for host review regardless of AI mode (12 regex patterns, English + Greek)
- **Custom keyword triggers** — host-defined phrases that always route to the host
- **Knowledge base** — per-property context (house rules, check-in, local tips) that shapes every reply
- **Language control** — force a reply language, or auto-detect from the guest

### Operations
- **Stripe billing** — Checkout, trials, subscriptions, webhook-driven activation, idempotent
- **GDPR tools** — guest data export (JSON), per-guest deletion
- **Analytics** — time-saved estimate, channel breakdown, 6-month message volume
- **Multi-host admin panel** — cross-account oversight

## Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│ Airbnb email    │    │ Booking.com     │    │ WhatsApp Cloud  │
│ Booking email   │    │ Messenger       │    │ Website widget  │
└────────┬────────┘    └────────┬────────┘    └────────┬────────┘
         │                      │                      │
         └──────────────────────┼──────────────────────┘
                                ▼
                   ┌──────────────────────────┐
                   │  Express API (ES mod.)   │
                   │  - HMAC verify           │
                   │  - Multi-property route  │
                   │  - Mode/schedule check   │
                   │  - Sentiment escalate    │
                   └────────────┬─────────────┘
                                │
              ┌─────────────────┼─────────────────┐
              ▼                 ▼                 ▼
       ┌─────────────┐  ┌─────────────┐  ┌─────────────┐
       │  Claude AI  │  │  Supabase   │  │  Resend     │
       │ (per-prop   │  │ (Postgres + │  │ (host alert │
       │  system     │  │  storage +  │  │  + guest    │
       │  prompt)    │  │  RLS where  │  │  notify)    │
       └─────────────┘  │  enabled)   │  └─────────────┘
                        └─────────────┘
                                │
                                ▼
                      ┌──────────────────┐
                      │  Stripe          │
                      │  (Checkout +     │
                      │   webhook        │
                      │   idempotency)   │
                      └──────────────────┘
```

## Tech stack

| Layer | Tech |
|-------|------|
| Backend | Node.js, Express, ES modules |
| Frontend | Plain HTML / CSS / JS (no framework, no build step) |
| Database | PostgreSQL (Supabase) |
| AI | Anthropic Claude SDK |
| Email | Resend (inbound webhooks + outbound notifications) |
| Payments | Stripe (Checkout, Connect, webhooks) |
| Messaging | WhatsApp Cloud API, Facebook Messenger, embeddable widget |
| Hosting | Linux VPS · PM2 · nginx · Let's Encrypt |
| Auth | JWT with version + purpose claims |

## Engineering notes

A few things that were harder than they sounded:

- **Webhook idempotency** — Stripe retries the same `payment_intent.succeeded` on timeout. Naïve handlers send two guest confirmation emails. The fix isn't just an idempotent DB write — every side effect (email send, host alert, internal mark) has to live behind a single `status === 'pending'` guard, not inside the same transaction as the DB transition. There's a bug-pattern entry about this in the internal docs.
- **OTA inbound parsing** — Airbnb and Booking.com don't have an "incoming message" API. The platform forwards guest messages as emails. Replyo parses them with channel-specific regex, validates Svix signatures + replay tokens, and routes by inferred property code. Each platform has its own quirks (Booking.com strips the property name on some templates).
- **Multi-tenant + multi-property** — one host can own multiple properties; one phone number can map to one *or more* properties; one inbound message has to find the right system prompt + KB. The routing chain has 5 levels of fallback and a deliberate "drop with warning" final state, because guessing wrong = telling Guest A about Guest B's house rules.
- **`property_settings` falsy traps** — UI toggles that are saved to the DB but never *read* in the handler are decorative. I introduced and then caught five of those (aiEnabled, sentimentEscalate, custom keywords, after-hours, sentiment-on-by-default). Internal `Known Bug Patterns` section in the project's CLAUDE.md catalogs them so I (and Claude Code) don't repeat the shape.
- **Stripe `return_url` doesn't carry custom params** — only `?payment_intent=...`. The confirmation page has to POST to a `finalize-booking` endpoint that retrieves the PI from Stripe directly. This also makes production resilient to webhook delay.
- **Gmail strips `display:flex`** — every multi-column layout in a Resend email is `<table role="presentation">`, not flex. Discovered when receipt rows started concatenating into one blob in Gmail clients.

## Status

Live with paying hosts in Greece. Multi-property, real payments, real on-call. Currently shipping an integration with [Bookerty](https://bookerty.com) (booking-engine partnership) that brings instant property-site generation onto the platform.

## Why the source is private

Replyo is a live commercial SaaS with paying customers, partner integrations, and an active security posture. The source isn't open. The decisions are.

---

*Built by [@nikmankyr](https://github.com/nikmankyr). For more projects see [my profile](https://github.com/nikmankyr).*
