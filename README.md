# Venture Circle v2: the proof ring

**Live demo:** https://claude.ai/artifact/3Z6VRtMKa3X35NkQ2L7gCT
(It opens on the Founder view. Use the tabs at the top to switch to Investor and Pilot KPIs. You can also download `index.html` and open it in any browser.)

Hi Aisha, this is my take on where Venture Circle could go next. I kept your mission of connecting early-stage founders with investors and backing them with practical learning. I rebuilt the format around one idea:

> **Every venture is a circle. Founders close it with proof, and investors see the proof instead of the pitch.**

![Founder view](screenshots/v2-founder.jpg)

## How it works

**Founder view: learn → prove → get seen**
- Each venture has a ring with 5 parts: **Problem, Customers, Traction, Team, Numbers**. Each part is worth 20 points.
- You fill a part by adding proof. Self-reported proof is worth 4 points and verified proof (customer reference, Stripe/bank linked, signed doc) is worth 8.
- Each part has a 2–3 minute lesson with a one-question check. Pass it and you get a ready-to-fill proof template, so the learning turns straight into action.
- At **60+ points** the venture goes live to investors. Under 60 it stays hidden and the app tells you your weakest part to work on next.
- **Bets** are public milestones ("3 care homes on a paid pilot by 31 Oct"). Investors see your hit rate.
- **Intro requests** have to say what the investor wants to learn, so there are no cold "let's chat" messages.

**Investor view: deal flow ranked by evidence**
- You set your thesis (sectors, stage, max cheque size) and only matching deals show up.
- Every card has the same layout: the proof ring, 4 KPIs (MRR, MoM growth, paying customers, runway), a proof-per-week sparkline, the bets hit rate and the ask.
- Open a deal to see every piece of evidence with a verified or self-reported badge, the use of funds and the bets timeline. You can request an intro from there.

![Investor view](screenshots/v2-investor.jpg)

**Pilot KPIs view (for us)**
- North star: **intros that turn into a first meeting within 14 days**.
- A scorecard with targets, a founder funnel and a live event log (`proof_added`, `lesson_passed`, `intro_requested`…) built from your own clicks. It shows how we'd actually measure the pilot.

![Pilot KPIs](screenshots/v2-pilot.jpg)

## Try this flow (2 minutes)
1. In **Founder**, open *Numbers* and answer the runway question. The proof field gets a template.
2. Add a proof with source *Customer reference*. It shows "checking…" and then "verified", and Tandem Care goes from 52 to 60, which makes it **live**.
3. Go to **Investor**. Tandem Care now shows up in the deal flow. Open it and request an intro.
4. Go back to **Founder**. Your request is in the inbox, and you can accept it.
5. Open **Pilot KPIs**. Every one of those steps is in the event log.

## v1 → v2 in short

| v1 | v2 |
|---|---|
| Covers 6 audiences (founders, investors, buyers, sellers, partners, learners) | Built around founder ↔ investor only. Buying/selling a business can come later |
| A listing is a name, an amount and one line | A listing is 5 parts of evidence, 4 KPIs, bets and use of funds |
| Learning sits in a separate tab | Each lesson is attached to the exact part of the ring you're missing |
| Anyone can post and every listing looks equal | Ventures need 60+ proof to be visible, and verified proof counts double |
| No way to measure if it works | North star, scorecard and an event log to measure the pilot |
| "Express interest" button | Intro requests have to include a real question |

## Tech
- One `index.html` file with vanilla JS and no build step or framework. Fonts come from Google Fonts.
- No backend. State is kept in `localStorage`, so everything stays in your browser.
- Hash routing (`#founder`, `#investor`, `#pilot`). Responsive down to phone width.
- Proof score = Σ per part min(20, 8 × verified + 4 × self-reported).
- To run it locally, open `index.html` in a browser.

## What production would need
Accounts and roles, a real database (e.g. Postgres/Supabase), proof verification (Stripe/Open Banking connections, reference checks), messaging and scheduling for intros, moderation, an event pipeline for the KPIs, and a legal review of anything that touches investment (FCA financial promotion rules).

All ventures, people and numbers here are fictional.

— Devanshu
