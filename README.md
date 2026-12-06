# Agents-Driven Projects Template (v2)

Project documentation templates for teams where **AI agents write and read the docs**: one agent owns one file, and every file says what it reads and who owns it.

v2 is a **tier-based kit**. Instead of a fixed set of documents for every project, you copy one kit, set the project's tier (T1 proof of concept … T7 mission-critical), and delete what that tier does not need. The kit is written for **Tier 4, small production**: a real product with real users and a small team.

> Looking for the old phase-folder layout (`1_REQUIREMENT` … `6_MAINTENANCE`, `AI-SDLC.md`)? It is kept in tag **`v1.0`**.

→ **[QUICKSTART.md](./QUICKSTART.md)**: set up a project in about five minutes.

## What is in the kit

```text
docs/
├── 00_Merge-Documents-Index.md        ← how the kit works: pattern, files per tier, frontmatter, swarm rules
├── business/   B1 Product Brief · B2 Project Plan · B3 Agreements · B4 Privacy & Compliance · B5 Outcome & Closure
├── software/
│   ├── AGENTS.md                      ← copy to your repo root
│   ├── construction/                  CON-01 Conventions … CON-06 Environments & Config
│   ├── SRS/        SRS-00-Overview  + SRS-NN-<Feature>   requirements, one complete file per feature
│   ├── SDD/        SDD-00-Overview  + SDD-NN-<Feature>   design
│   ├── UX/         UX-00-Overview   + UX-NN-<Feature>    flows, screens, states (visuals in Figma)
│   ├── Test-Plan/  TP-00-Strategy   + TP-NN-<Feature>
│   ├── Test-Record/ TR-00-Overview  + TR-NN-<Release>
│   ├── Security/   SEC-00-Overview  + SEC-NN-<Feature>   sensitive features only
│   ├── Data/       DATA-00-Overview + DATA-NN-<Pipeline>  optional
│   ├── AI/         AI-00-Overview   + AI-NN-<Feature>    optional
│   └── adr/        ADR-0000-Template
├── ops/        O1 Release & Deployment · O2 Runbook · O3 CHANGELOG · O4 User Guide
└── roles/      R00-Roles-Index + 5 fleet folders: one note per position (who owns and reviews each file)
examples/       filled-in AGENTS.md per stack, linked to the stack checklists
```

**Two rules hold the kit together:**

1. **An index plus one complete document per unit.** Each `software/` folder has an `XX-00` index (the list of units plus project-wide rules) and one whole document per feature. `SRS-03-Checkout.md` holds everything the requirements say about checkout: needs, stories, acceptance criteria, rules, NFR, DoD and open questions.
2. **The same number everywhere.** Feature F-03 is `SRS-03`, `SDD-03`, `UX-03`, `TP-03` and, if needed, `SEC-03`. An agent or person working on "feature 03" finds every file by its number.

## Files per tier

| Tier | Fixed files | Per feature | Per release |
|---|---|---|---|
| T1 POC | 2 | — | — |
| T2 MVP | 6 | SRS-NN | — |
| T3 Internal tool | 11 | SRS-NN | — |
| **T4 Small production** | **18** | SRS-NN, SDD-NN, TP-NN (+ SEC-NN if sensitive) | TR-NN |
| T5 Medium production | 19 | same | TR-NN |
| T6–T7 | 20–22 + full standalone documents | same | TR-NN |

Example: a T4 product with 5 features (2 of them sensitive) and 3 releases has 18 + 15 + 2 + 3 = **38 files**, plus UX files if it has a UI.

## Using it with Obsidian

The docs are plain Markdown with Obsidian conventions, so they work as a vault.

- **Open `docs/` (or your project's `docs/`) as a vault.** File names are unique, so `[[SRS-00-Overview]]`-style wikilinks resolve without paths.
- **Frontmatter shows as Properties.** `kit_file`, `owner_persona`, `reads`, `from_tier` and the other fields are listed in `docs/00_Merge-Documents-Index.md`. You can query them with Dataview or Bases, for example to list every file a position owns.
- **Mermaid renders natively** in Obsidian and on GitHub.
- **Some links are intentionally unresolved.** Governance chapters (G1–G3, T6+) are named in `roles/` but not published. The `expands_into` field and the *Expands into:* lines link to full single-purpose templates (`[[Business-Case]]`, `[[Risk-Register]]`, …) and to the tier-kit design notes (`[[00_Tier-Kits-Index]]`, `[[01_Chapter-Catalog]]`). Those live in the maintainer's catalog and are not published here. Read them as names of the documents to create when a section outgrows its file. In Obsidian, clicking one creates an empty note, so don't click them by accident.
- **On GitHub**, wikilinks show as raw `[[…]]` text. Everything else renders normally.

## How agents use it

1. `AGENTS.md` at the repo root loads every session. It points to `docs/`.
2. Every file's frontmatter says which position owns it (`owner_persona`), who reviews it (`reviewer_persona`) and what to read first (`reads`). That gives the order of work for each feature: **SRS-NN → SDD-NN + UX-NN → TP-NN → SEC-NN**, and **TR-NN** per release.
3. Give each agent one position. Its note in `docs/roles/` says what it owns, reviews and reads, who it hands off to, and what it must not do.
4. Agents do not guess. Open questions go in the feature's `SRS-NN` §6, or in `SRS-00` §6 if they cross features.
5. IDs carry the feature number (`US-03.2`, `AC-03.2.1`, `TC-03.4`), so the test record can trace requirements to tests.

## Roles and fleets

Every file has exactly one owner position. The 17 positions are grouped into five fleets; start at `docs/roles/R00-Roles-Index.md`.

| Fleet | Job | Positions |
|---|---|---|
| Manager | Why and when: goals, scope, plan, change approval, closure | product-manager, project-manager |
| Designer | What and how, before code | business-analyst, software-architect, ux-designer |
| Worker | Builds it | tech-lead, software-engineer, data-engineer, ml-engineer |
| Auditor | Checks it independently | qa-lead, qa-engineer, security-engineer, compliance-officer, safety-engineer |
| Operator | Ships, runs and explains it | devops-engineer, site-reliability-engineer, technical-writer |

Positions are hats, not headcount: at small tiers one agent covers several. The hats table in the roles index says which.

## Standards behind it

Each chapter is a work product in the spirit of **ISO/IEC 29110** (very small entities). **ISO/IEC/IEEE 15289** allows information items to be combined or split, which is what the tiers do. Section content follows IEEE 29148 (requirements), ISO/IEC/IEEE 42010 (architecture), ISO/IEC/IEEE 29119 (testing), ISO/IEC 25010 (quality), OWASP ASVS (security) and ISO/IEC 42001 (AI), scaled down to the tier.

## Maintainers

`docs/` is published from the maintainer's Obsidian vault, which is the source of truth. Issues and PRs are welcome here; accepted changes are ported back to the vault so the next publish keeps them.
