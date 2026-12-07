<div align="center">

# ADHD Check

**A short browser game for children aged 6 to 12, and a web app that helps parents find the right next step.**

🥈 **2nd place, BeHealth Hackathon 2026**<br>
🥇 **1st place, UniHub Hackathon**: qualified directly for the **CIVIS Innov'Spheres hackathon in Dakar**

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![Phaser](https://img.shields.io/badge/Phaser-4-1f6feb)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-EU-3ECF8E?logo=supabase&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-test%20mode-635BFF?logo=stripe&logoColor=white)

</div>

---

> [!IMPORTANT]
> ADHD Check is an **orientation tool, not a diagnosis**. It never shows an ADHD probability or severity, and it has not been clinically validated. The intended purpose is in [docs/02-specification-cahier-des-charges.md](docs/02-specification-cahier-des-charges.md), section 2.

## What it is

A hackathon project (team of 4 to 5, started 2026-10-19) with two parts:

| | Child app | Parent web app |
|---|---|---|
| **Who** | Children aged 6 to 12 | Parents |
| **Where** | Browser on a tablet or phone (possibly a PWA), at `/play` | Browser on a phone or laptop |
| **What** | A short serious game. Gameplay measures (reaction-time variability, omissions, commissions, off-target taps) are scored on the server with transparent, illustrative rules | Account, child profile, a result card that says whether a professional assessment is recommended, the next step to the right professional, parent-chosen missions tracked over time, and a detailed PDF report bought once per session (9.99 EUR, Stripe test mode) and an email with a link to it behind login (the PDF is not attached) |

## Recognition

| | Event | Result |
|:---:|---|---|
| 🥈 | BeHealth Hackathon 2026 | 2nd place |
| 🥇 | UniHub Hackathon | 1st place, with direct qualification for CIVIS Innov'Spheres |
| 🌍 | CIVIS Innov'Spheres hackathon, Dakar | Qualified |

## Quick start

> **First time?** Follow [docs/SETUP.md](docs/SETUP.md) to install and run the app.
> **Building?** Read [docs/04-work-split.md](docs/04-work-split.md) first: who does what, and your first 2 hours.

```bash
npm install
npm run dev            # the web app (parent pages + the child game at /play)
npm test               # all tests (Vitest)
npm run typecheck
npm run check:secrets  # run before every commit
```

## Repository layout

```text
apps/
  web/          Next.js app: parent pages and the child game at /play
packages/
  contracts/    shared types for every boundary (game, API, dashboard, sensors)
  game/         the Phaser mini-games
  scoring/      deterministic, versioned scoring rules
  sensors/      on-device camera and microphone aggregates
supabase/       database schema and row-level security
docs/           user needs, specification, progress plan, setup
research/       evidence base, competitors and regulation, tech stack, game design
```

## Documentation

| # | Document | What it holds |
|:---:|---|---|
| 1 | [User needs](docs/01-user-needs.md) | Who the users are and what they need (UN-xx), with sources and traceability |
| 2 | [Specification](docs/02-specification-cahier-des-charges.md) | The build reference: intended purpose, scope, FR and NFR with acceptance criteria, architecture, JSON contracts, data model, open decisions |
| 3 | [Progress plan](docs/03-progress-plan.md) | Roles, milestones, progress tracker, definition of done, demo checklist, working rules |
| 4 | [Literature and unmet need](research/01-literature-unmet-need.md) | Evidence base (PubMed-cited) |
| 5 | [Competitors and regulation](research/02-competitors-and-regulatory.md) | Competitors, MDR classification, AI Act, GDPR |
| 6 | [Tech stack](research/03-tech-stack.md) | Stack, timing constraints, contracts, 48 h plan |
| 7 | [Game design](research/04-game-design-symptom-mapping.md) | Symptom-to-game mapping, mini-games, AI choice, scoring code |
| 8 | [Business model canvas](research/05-healthcare-business-model-canvas.md) | Healthcare Business Model Canvas: all blocks, market size, channels, revenue |
| 9 | [TODO](TODO.md) | Open research and team decisions |

## Rules for everyone

- 🔒 **No secrets** in this public repo. `.env.example` holds variable names only.
- 👤 **No real personal data.** Demo data are synthetic.
- 📚 **Every figure has a source.** Each number in the pitch comes from the research files, with its source.
