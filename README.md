# StadHub

Design prototype and product brief for **StadHub**, an amateur football platform for Egypt. Players join casual pickup games ("Hagz") and register for tournaments; academy organisers run tournaments, collect entry fees through in-app escrow and get paid out automatically.

**Status: prototype only.** This repository holds the product brief and a click-through HTML prototype. There is no application code, no backend and no database here, and the product was never launched. Every team, player and amount you see in the prototype is mock data.

**Live preview:** https://ahmed619mahmoud.github.io/stadHub/stadhub_full_platform_prototype.html

![StadHub prototype](screenshots/prototype.png)

## What is in the repo

| File | What it is |
| --- | --- |
| `stadhub_full_platform_prototype.html` | Click-through prototype of the three portals: player app, organiser dashboard, admin panel. One file, no build step, no dependencies beyond Google Fonts. |
| `CLAUDE.md` | Product brief: vision, portals, stack decisions, design tokens, data model, business rules, build phases. |

## Open the prototype

- Live: https://ahmed619mahmoud.github.io/stadHub/stadhub_full_platform_prototype.html
- Or download the HTML file and open it in a browser.

## Planned stack (from the brief, not built)

Next.js (App Router, TypeScript), Tailwind CSS, Supabase (Postgres, auth, storage), Paymob for payments, Vercel for hosting.

## The idea

Two sides of a marketplace:

- **Players** join casual games and register for real tournaments.
- **Organisers** (academies and venues) create tournaments, take entry fees safely and get paid out.

The problem it addresses: amateur leagues in Egypt collect money by hand over WhatsApp and cash, and players do not trust organisers with it. The brief proposes escrow (money held until a match is confirmed played) plus a reliability score built from no-shows, ratings and payment history.

## Honest note

An unfinished personal project. The prototype shows the intended flows and design, not a working product. Nothing in this repository is client work, and no real customer or payment data exists.
