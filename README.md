# AI Speed-to-Lead Agent — live demo

An AI receptionist that **catches, qualifies, and books inbound leads in under 60 seconds** — so local
businesses stop losing enquiries to slow follow-up.

### ▶ Live demo: https://aleks-drozy.github.io/speed-to-lead-demo/

Open it, hit **▶ Play demo** to watch a lead get captured automatically, then switch to **Owner view** to
see the lead land with an ROI readout. You can also type your own messages — it understands free text, not
just button taps.

## What it does
A visitor to a (mock) Dublin plumbing business gets an instant AI reply, is qualified (issue, urgency,
contact, area), booked into a slot, and the owner is notified — with a lead-inbox dashboard showing
"leads caught vs missed."

## Highlights
- **Type or tap** — natural free-text understanding, not a rigid button tree.
- **Instant, human-feeling chat** — typing indicators, timestamps, "replied in 2s."
- **Owner dashboard** — real-time lead capture + a missed-revenue ROI pitch.
- **One-line rebrand** — a single `CONFIG` block sets the business, colours, services, and ROI copy.
- **Fully responsive**, accessible, and self-contained (no build, no external calls).

## Tech
- **This prototype:** vanilla HTML/CSS/JS — a scripted conversation engine, zero external dependencies.
- **Production version:** Next.js embeddable widget + Claude (Haiku) for the conversation + Cal.com/Google
  Calendar for booking + Supabase (multi-tenant, RLS) for the lead store + Resend/Twilio for owner alerts.

## Run locally
Just open `index.html` in any browser — no server or keys required.

---
Built by [Aleksandrs Drozdovs](https://aleksandrs-portfolio.vercel.app) · Dublin, 2026.
