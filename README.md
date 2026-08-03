# PIXEL — Homepage Preview

A single self-contained `index.html` — no build step, no dependencies,
no external assets besides Google Fonts. Everything (logo, six client
project images) is embedded inline.

## Deploy to Vercel

**Fastest — Vercel CLI, no GitHub needed:**
1. Unzip this folder and open a terminal inside it.
2. `npm i -g vercel` (skip if already installed).
3. Run `vercel` and follow the prompts to link/create a project.
   You'll get a live URL in under a minute.
4. Run `vercel --prod` when you want it on the production URL.

**Via GitHub + the Vercel dashboard:**
1. Push this folder to a new GitHub repo.
2. In Vercel: New Project → Import that repo.
3. Framework preset: "Other" — it's static HTML, so no build command
   or install step is needed. Leave those fields blank.
4. Deploy.

Either path works with zero configuration — there's nothing to build.

## What's real vs. placeholder
- **Real:** the six client projects (Dhaka Chronicles, MON — BITMUN,
  Legacy MMA Combat Gym, Heritage Carnival, Nova, Utshab Supermarket),
  the PIXEL logo, the colour palette (sampled directly from your logo
  files), and the copy voice.
- **Placeholder, clearly marked in the page:** contact email, phone,
  WhatsApp, social links, office address. Swap these for the real
  details whenever you have them.
- **Not in this file yet:** the other ~15 routes (services subpages,
  about, process, case-study pages, insights, legal, admin/CMS), a
  Value Proposition section, an About-preview section, real client
  testimonial quotes (none supplied yet — none were invented), and a
  working contact form (the current CTAs are `mailto:` links; a real
  intake form needs a backend or a service like Formspree once you
  want one).

## Motion in this build
Animated gradient hero text, scroll-reveal on service/work cards and
section headings, a cursor pixel-trail (desktop, outside the hero —
the hero has its own reactive pixel field), a glowing pulse on primary
buttons, a light-sweep hover on work cards, a pulsing dot on the active
process step, and a breathing loader mark. All of it respects
`prefers-reduced-motion` — anyone with that setting on gets the calm,
static version automatically, no exceptions.
