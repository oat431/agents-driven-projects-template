# QUICKSTART: from zero to an agent-ready project

The kit in `docs/` is written for **Tier 4 (small production)**. It also contains what lower and higher tiers need, so you copy it once and then delete what your tier does not use.

## 1. Copy the kit

```bash
cp -r path/to/agents-driven-projects-template/docs ./docs
mv docs/software/AGENTS.md ./AGENTS.md      # agents read the repo root first
```

For a filled-in `AGENTS.md`, start from the closest stack in `examples/` (Spring Boot, FastAPI, Next.js, Nuxt, monorepo, batch, infra).

## 2. Pick your tier and prune

Set the tier in `docs/business/B1-Product-Brief.md` §3 (tailoring). Then delete what your tier does not use:

- **Files:** every file has `from_tier` in its frontmatter. Delete files whose `from_tier` is above your tier.
- **Sections:** headings carry a tier tag such as `· T4+` or `· T5+`. Delete sections above your tier.
- **Optional chapters:** keep `UX/` only if there is a UI, `Data/` only for data pipelines, `AI/` only for an LLM/ML feature, and `SEC-NN` only for sensitive features.

| Tier | Keep |
|---|---|
| T1 POC | B1, AGENTS.md |
| T2 MVP | + CON-01–03, SRS-00, one SRS-NN per feature, ADRs |
| T3 Internal | + SDD-00, TP-00, O1–O3 |
| T4 Small production | + B2, B5, CON-04–06, TR-00, SEC-00; SDD-NN and TP-NN per feature; TR-NN per release |
| T5+ | Everything, and split sections into full documents as they grow |

## 3. Fill in the fixed files

Work in this order. Each file's `reads` field lists what it depends on.

1. `docs/business/B1-Product-Brief.md`: problem, users, scope, tier.
2. `AGENTS.md`: how to run, stack, project map, rules. Keep it under about 2 KB, because agents load it every session.
3. `docs/software/construction/CON-01…`: conventions, git workflow, build and dependencies.
4. `docs/software/SRS/SRS-00-Overview.md`: the feature list (F-01, F-02, …), glossary, and the NFR and DoD baselines.

## 4. One set of files per feature

For feature **F-03 Checkout**, copy the `-NN-` templates and use the same number in every folder:

```bash
cp docs/software/SRS/SRS-NN-Feature-Name.md       docs/software/SRS/SRS-03-Checkout.md
cp docs/software/SDD/SDD-NN-Feature-Name.md       docs/software/SDD/SDD-03-Checkout.md
cp docs/software/Test-Plan/TP-NN-Feature-Name.md  docs/software/Test-Plan/TP-03-Checkout.md
# + UX-03 if the feature has a UI, SEC-03 if it is sensitive
```

Add the feature's row to each `-00-` index. The order of work is **SRS-NN → SDD-NN + UX-NN → TP-NN → SEC-NN**. Each release gets one **TR-NN**.

## 5. First conversation with your agent

```text
Read AGENTS.md and docs/software/SRS/SRS-00-Overview.md.
We are building feature F-03. Read docs/software/SRS/SRS-03-Checkout.md,
then write docs/software/SDD/SDD-03-Checkout.md from its template.
Put open questions in SRS-03 §6 instead of guessing.
```

With a swarm of agents, give each agent one file and the persona named in that file's `owner_persona`. The swarm rules are in `docs/00_Merge-Documents-Index.md`.

## 6. When to grow

- **A section outgrows its file:** split it into its own document. The `expands_into` field names the full template for it.
- **The project moves up a tier:** bring back the sections tagged for the new tier from this repo.
- **Stale docs are worse than none:** update the feature's files in the same PR as the code.
