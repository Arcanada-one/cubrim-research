# Cubrim Research — Project canon

Standard: ProjectCanon/v1 (Arcanada project-canon mandate). This repository is a curated public publication surface.
The canon describes how the publication program is run and reported; it adds no research claim, performance claim or
release claim. Proprietary implementation, private experiments and commercial terms stay out of it.

## 1. Identity

| Field | Value |
|---|---|
| Project | Cubrim Research: public research questions, evaluation methodology and roadmap for Cubrim |
| Repository | Arcanada-one/cubrim-research (public) |
| Space / task prefix | Cubrim (task prefix CUBR) |
| Owner role(s) | Cubrim-SWE (repository and canon); Cubrim-Brain (scientific and product review) |
| Integrator | Cubrim-SWE |
| Status | active |
| Canon revision | r1, 2026-12-12 |

## 2. Purpose and direction

- Mission: give researchers and evaluators a reviewed, reproducible account of the questions Cubrim studies and of how
  its results must be reported, without distributing proprietary implementation.
- Direction (12 months): move from an agenda and methodology to reviewed evidence: an audited source catalogue, the
  first reviewed articles and measured summaries that follow METHODOLOGY.md, recorded negative results.
- Goals:
  - R1 — publish an audited source catalogue for at least one agenda question (metric `source_catalogue_entries`,
    horizon NOT_DECIDED; decider: Cubrim-Brain, at the first agenda-question selection).
  - R2 — publish the first reviewed result that meets METHODOLOGY.md, including restoration outcome
    (metric `published_results`, horizon NOT_DECIDED; decider: Cubrim-Brain, at the first agenda-question selection).
  - R3 — keep the publication manifest exact: every published file listed with a matching SHA-256
    (metric `manifest_integrity`, target 100 %, continuous).
- North-star metric: `published_results` — reviewed results with a complete evidence package.
- Non-goals: product source, release binaries, benchmark campaigns run from this repository, universal rankings,
  licensing changes, unreviewed exports.

## 3. Autonomy

- target_level: NOT_DECIDED (publication is a reviewed human-and-agent process; no automated publishing).
- demonstrated_level: NOT_MEASURED (no assessment certificate).
- authorized_level_cap: NOT_DECIDED; owner DEUS-Arcana with Cubrim-Brain.
- effective_level per action class: edit drafts — agent; publish a new document — only after the review in
  CONTRIBUTING.md; licensing, history rewrite, permissions — hard gate (repository AGENTS.md).
- Hard gates: Supreme Directive; Publisher mandate for any external announcement; no secrets, customer data or
  patent-sensitive detail; public English-only surface.

## 4. Path

- Milestones: source catalogue for one question (evidence: catalogue file with the fields in RESEARCH-AGENDA.md,
  reviewed); first reviewed result (evidence: evidence package per METHODOLOGY.md); translations kept in step
  (evidence: manifest lists every language file with matching hashes).
- Next three steps: (1) recorded: Cubrim-Brain review, 2026-12-12; (2) publish this canon and reports/ with a
  regenerated PUBLICATION.json — Cubrim-SWE; (3) choose the first agenda question for a source catalogue —
  Cubrim-Brain.
- Verification: link, unit, attribution and rights review per CONTRIBUTING.md; manifest hash check before each push.
  Refusal: no publication without review; rollback: revert the commit and regenerate the manifest.
- Dependencies: the Cubrim project canon (parent program, private repository).

## 5. Reporting contract

Cadence: monthly, and on every publication. Report of record: `reports/self-report.json` and `reports/SELF-REPORT.md`
in this repository.

| metric | definition | unit | source of measurement | collection method | frequency | target | latest value | measured at |
|---|---|---|---|---|---|---|---|---|
| published_results | reviewed results with a complete evidence package | count | PUBLICATION.json and repository tree | file read | monthly | NOT_DECIDED | 0 | 2026-12-12 |
| questions_open | agenda questions without a reviewed answer | count | RESEARCH-AGENDA.md | file read | monthly | N/A | 6 | 2026-12-12 |
| questions_closed | agenda questions with a reviewed answer | count | RESEARCH-AGENDA.md | file read | monthly | N/A | 0 | 2026-12-12 |
| negative_results | recorded negative results | count | repository tree | file read | monthly | N/A | 0 | 2026-12-12 |
| source_catalogue_entries | audited source records | count | repository tree | file read | monthly | NOT_DECIDED | 0 (no catalogue) | 2026-12-12 |
| manifest_integrity | published files whose SHA-256 matches PUBLICATION.json | % | PUBLICATION.json | hash check | per push | 100 | 100 (19 of 19 listed files match, in the publishing commit) | 2026-12-12 |
| deployment_frequency | deploys | — | — | — | — | N/A | N/A: no deployment; publication is the commit | — |
| test_pass_state | checks on main | — | — | — | — | N/A | N/A: no CI in this repository | — |
| dependency_alerts | open Dependabot alerts | count | GitHub Dependabot API | API read | monthly | 0 | 0 | 2026-12-12 |
| autonomy_share | changes delivered without human review | % | commit history | — | — | N/A | N/A: every publication needs review | — |
| cost_monthly | spend attributable to this repository | USD | — | — | — | N/A | N/A: no hosting or paid service | — |

Missing is NOT_MEASURED, never zero and never a pass.

## 6. Links

README.md, AGENTS.md, ROADMAP.md, RESEARCH-AGENDA.md, METHODOLOGY.md, CONTRIBUTING.md, PUBLICATION.json,
reports/SELF-REPORT.md.

## 7. Canon history

| Revision | Date | Author role | Change |
|---|---|---|---|
| r1 | 2026-12-12 | Cubrim-SWE | First project canon; Cubrim-Brain review 2026-12-12 (four edits applied) |
