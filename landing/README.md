# Shortlist — validation landing page

A single-file landing page to test demand for the India resume-tailor **before**
we build the app. Design: Hallmark "Coral" theme (warm, trustworthy). No fake
reviews or invented stats — every claim is honest.

**"Shortlist" is a working name.** Easy to change: find/replace it in `index.html`.

## Before it goes live — fill in 2 things

Open `index.html` and replace these placeholders:

1. **Email capture** — the form `action`:
   ```
   action="https://formspree.io/f/REPLACE_WITH_YOUR_FORM_ID"
   ```
   Create a free form at [formspree.io](https://formspree.io) and paste its endpoint.
   (Or swap in Google Forms, Tally, or a Supabase endpoint later.)

2. **WhatsApp link** — the `wa.me` number (primary channel for India):
   ```
   href="https://wa.me/91XXXXXXXXXX?text=..."
   ```
   Use your number in international format, no `+` or spaces (e.g. `919876543210`).

That's it. The score animation and everything else work with no backend.

## Deploy (free, ~2 minutes)

Easiest: drag the `landing/` folder onto [vercel.com](https://vercel.com) or
[netlify.com], or connect this repo and set the project root to `landing`.
It's static HTML — any static host works, including GitHub Pages.

## The validation test

1. Ship this page.
2. Post in 2–3 college / job WhatsApp & Telegram groups, r/resumes, LinkedIn.
3. For anyone who signs up, tailor their resume **by hand** using Claude (no app yet).

**Go / no-go after ~3 days:**
- 50+ signups, or 5+ people who pay ₹49 → build the app.
- Under 30 signups → change the niche or the message.

Spend stays near zero; we learn the one thing that matters — will people pay us.
