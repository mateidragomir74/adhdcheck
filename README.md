<div align="center">

# ADHDCheck

**We get families ready before the first ADHD visit, and keep clinicians informed after it.**

*Parents prepare. Clinicians decide.*

🥈 **2nd place, BeHealth Hackathon 2026**<br>
🥇 **1st place, UniHub Hackathon**: qualified directly for the **CIVIS Innov'Spheres hackathon in Dakar**

![Children aged 6 to 12](https://img.shields.io/badge/children-6%20to%2012-2bb3a3)
![Romania, then the EU](https://img.shields.io/badge/market-Romania%2C%20then%20the%20EU-1f2a4d)
![Pilot, not CE marked](https://img.shields.io/badge/status-pilot%2C%20not%20CE%20marked-e0a526)
![Sold to clinics](https://img.shields.io/badge/business-licence%20per%20clinic-635BFF)

</div>

---

> [!IMPORTANT]
> ADHDCheck is a pilot. It is **not CE marked** and has not been validated in a clinical study. Parents never see a verdict, and the app never refers anyone: the clinician reads the file and makes every decision. The intended purpose is in [docs/02-specification-cahier-des-charges.md](docs/02-specification-cahier-des-charges.md), section 2.

## The problem

**Parents don't know what to do. Doctors don't have the time.**

| | | Source |
|---|---|---|
| **~4 in 100** | children with ADHD in Romania reach a specialist | Salvați Copiii / CURS |
| **10x fewer** | psychiatrists for children than for adults: 0.56 vs 5.66 per 100,000 people | PubMed 34873851 |
| **4 in 10** | parent forms never come back, so specialist time goes on paperwork | 2021 practice review (59% returned) |
| **~77,000** | children aged 6 to 12 in Romania may have ADHD (estimate) | [research/01](research/01-literature-unmet-need.md) |

## Our solution: one link, two phases

1. 🔗 **The clinic sends the family a link** when the visit is booked.
2. 🎮 **At home, the child plays six mini-games with Luma** (10 to 15 minutes), and parent and teacher fill in the standard questionnaires.
3. 📋 **The clinician opens the scored file** at the first visit.
4. 📈 **After the first visit**, a short weekly check shows the child's trend between visits.

| Phase 1 · At home | Phase 2 · In clinic | Who pays |
|---|---|---|
| **The family prepares.** The child plays the game. The parent sees *"your file is ready"*, never a verdict. | **The clinician decides.** The file at the first visit, then a weekly check and a trend. | **The clinic.** A licence per clinic. Always free for families. |

## Who it is for

| Clinician (user) | Clinic manager (buyer) | Parent and child |
|---|---|---|
| **Task:** assess, then follow the child over time | **Who:** owner or practice manager of a private clinic | **Parent:** a clear path, nothing to interpret alone |
| **Pain:** missing forms, little time, conflicting reports | **Cares about:** more children seen with the same staff | **Child, 6 to 12:** a game, never a score |
| **Gain:** a ready, scored file | **Pays:** a monthly licence | **Data:** nickname and birth year, EU servers |

## Go-to-market: sell to clinics, let doctors bring the families

| Beachhead | Go-to-market | Why clinics |
|---|---|---|
| Private child psychiatry and psychology practices in Romania | 1. Leading doctors and ADHD associations | QbTest grew through clinics: 79 NHS trusts |
| Referrers: GPs and paediatricians | 2. Free pilot with 1 to 3 clinics | Consumer mental health apps close most often |
| Later: public hospitals, insurers | 3. Publish the pilot, then sell licences | Clinicians control adoption |

**Market:** 1,452,261 children aged 6 to 12 in Romania; 31,711,259 in the EU27 (Eurostat, 2025).

## Recognition

| | Event | Result |
|:---:|---|---|
| 🥈 | BeHealth Hackathon 2026 | 2nd place |
| 🥇 | UniHub Hackathon | 1st place, with direct qualification for CIVIS Innov'Spheres |
| 🌍 | CIVIS Innov'Spheres hackathon, Dakar | Qualified |

---

## For developers

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![Phaser](https://img.shields.io/badge/Phaser-4-1f6feb)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-EU-3ECF8E?logo=supabase&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-test%20mode-635BFF?logo=stripe&logoColor=white)

> **First time?** Follow [docs/SETUP.md](docs/SETUP.md) to install and run the app.
> **Building?** Read [docs/04-work-split.md](docs/04-work-split.md) first: who does what, and your first 2 hours.

```bash
npm install
npm run dev            # the web app (family and clinician pages + the child game at /play)
npm test               # all tests (Vitest)
npm run typecheck
npm run check:secrets  # run before every commit
```

> [!NOTE]
> The prototype was first built for parents (a result card and a one-off PDF report paid with Stripe in test mode). The move to clinics is described in the strategy update; some pages still follow the first version.

### Repository layout

```text
apps/
  web/          Next.js app: family and clinician pages, and the child game at /play
packages/
  contracts/    shared types for every boundary (game, API, dashboard, sensors)
  game/         the Phaser mini-games
  scoring/      deterministic, versioned scoring rules
  sensors/      on-device camera and microphone aggregates
supabase/       database schema and row-level security
docs/           user needs, specification, progress plan, setup
research/       evidence base, competitors and regulation, tech stack, game design
```

### Documentation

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

### Rules for everyone

- 🔒 **No secrets** in this public repo. `.env.example` holds variable names only.
- 👤 **No real personal data.** Demo data are synthetic.
- 📚 **Every figure has a source.** Each number in the pitch comes from the research files, with its source.
