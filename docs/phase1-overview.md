# Phase 1: FAIR4RS reproducibility audit

Dec 18, 2026 · @Lowri

## Purpose and research question

Phase 1 answers RQ1: how FAIR is current practice in neuroimaging analysis, and what structural factors predict compliance? It is a FAIR4RS compliance audit of published neuroimaging analyses, scored against the 17 FAIR4RS criteria (Barker et al., 2022).

Phase 1 diagnoses the problem. Phase 2 builds a workflow standard in response, and Phase 3 tests its uptake. The failure modes Phase 1 finds are meant to set the priorities for the Phase 2 schema, so the schema is not designed on assumption.

The audit asks three questions:

- **Is it improving?** Trend since 2012, and change around BIDS, Neurodesk and funder mandates.
- **What predicts it?** Journal, country, funder, subdomain, platform use.
- **Can you actually get it?** Whether code and data can be retrieved and run, not just whether availability is declared.

## Scope and data sources

The audit covers published analyses in three neuroimaging subdomains, with QSM as the primary focus.

| Item | Plan |
| --- | --- |
| Subdomains | QSM (primary), diffusion MRI, structural segmentation |
| Databases | PubMed and Embase, chosen because both support re-runnable searches with stable exports |
| Date range | 2012 onwards, so change over time can be assessed |
| Search | Systematic search strategy defined per subdomain |
| Inclusion | Papers that present neuroimaging analysis results and reference research software |
| Sample | A subset of the search frame, because the frame is large. Selection approach and size not yet decided |

Metadata to collect for each paper: journal, authors, institution, country of the corresponding author, funding body, year, subdomain, citation count, and whether the analysis used a platform such as Neurodesk.

The audit’s own method should meet the standards it assesses, which is why stable, re-runnable searches matter.

## The 17 FAIR4RS criteria

The audit scores against the 17 FAIR4RS sub-principles, quoted below from [Barker et al. (2022), Scientific Data](https://doi.org/10.1038/s41597-022-01710-x). They are written for software; how each one is adapted to an analysis as the unit is still an open decision.

| Principle | ID | Criterion |
| --- | --- | --- |
| Findable | F1 | Software is assigned a globally unique and persistent identifier. |
| Findable | F1.1 | Components of the software representing levels of granularity are assigned distinct identifiers. |
| Findable | F1.2 | Different versions of the software are assigned distinct identifiers. |
| Findable | F2 | Software is described with rich metadata. |
| Findable | F3 | Metadata clearly and explicitly include the identifier of the software they describe. |
| Findable | F4 | Metadata are FAIR, searchable and indexable. |
| Accessible | A1 | Software is retrievable by its identifier using a standardised communications protocol. |
| Accessible | A1.1 | The protocol is open, free, and universally implementable. |
| Accessible | A1.2 | The protocol allows for an authentication and authorization procedure, where necessary. |
| Accessible | A2 | Metadata are accessible, even when the software is no longer available. |
| Interoperable | I1 | Software reads, writes and exchanges data in a way that meets domain-relevant community standards. |
| Interoperable | I2 | Software includes qualified references to other objects. |
| Reusable | R1 | Software is described with a plurality of accurate and relevant attributes. |
| Reusable | R1.1 | Software is given a clear and accessible license. |
| Reusable | R1.2 | Software is associated with detailed provenance. |
| Reusable | R2 | Software includes qualified references to other software. |
| Reusable | R3 | Software meets domain-relevant community standards. |

The four principles as the paper states them:

- **Findable:** software, and its associated metadata, is easy for both humans and machines to find.
- **Accessible:** software, and its metadata, is retrievable via standardised protocols.
- **Interoperable:** software interoperates with other software by exchanging data and/or metadata, and/or through interaction via APIs, described through standards.
- **Reusable:** software is both usable (can be executed) and reusable (can be understood, modified, built upon, or incorporated into other software).

## Unit of analysis and scoring

Each paper gets a score per FAIR principle (Findability, Accessibility, Interoperability, Reusability) and an overall FAIRness score.

FAIR4RS criteria were written for software, but the audit assesses papers, and most papers combine established tools with code the authors wrote. Scoring the established tools alone would tell us little, because a widely used package meets criteria like persistent identification regardless of what the authors did.

The working protocol is:

- Score the analysis as a whole against criteria adapted for that unit: whether the combination of tools, versions, parameters and author-written code is findable, accessible, interoperable and reusable.
- Where a paper contributes software of its own, score that artefact separately and report it alongside.
- Pilot the protocol before the main audit begins and refine it on that pilot.

The unit of analysis has to be fixed in advance. It determines what a FAIRness score means, and a protocol settled after scoring has begun cannot be applied consistently across the corpus.

## Scoring agent and validation

A scoring agent will apply the 17 criteria to each paper so the audit is feasible at scale. Karakuzu et al. (2024) showed language models can assess reproducibility practices in MR neuroimaging. Where code or repositories can’t be located automatically, the agent flags the paper for manual verification.

Validation:

- A subset of papers is scored independently by the agent and by three neuroimaging researchers.
- Agreement between the human raters is measured with an appropriate inter-rater reliability statistic.
- The agent’s scores are compared against the human consensus, reported per criterion rather than in aggregate.

Three raters are used because the QSM scoping review was charted by a single rater, so its method fell short of the standard it applied.

Disagreements are analysed, not just reported as an error rate. The question is which of the 17 criteria an agent can assess reliably. Evidence from comparable tasks suggests this varies by criterion, and that agreement can be inflated by chance and dataset imbalance (Khraisha et al., 2024). Criteria the agent applies inconsistently are likely loosely specified, which gives Phase 2 a concrete starting point.

The audit also records whether code and data are actually retrievable. The BRIDGE project used two datasets labelled open access that still needed substantial work before analysis, so declared availability is not enough on its own.

## Planned analyses

| Analysis | What it tests |
| --- | --- |
| Predictors of compliance | Whether journal, country of corresponding author, funding body, year, subdomain and platform use predict FAIR compliance, using regression and classification models. Serghiou et al. (2021) found transparency varied by country, journal and publisher in biomedicine; whether this holds for neuroimaging software is unknown |
| Change over time | The overall trend since 2012, and whether changes coincide with the BIDS publication, the growth of Neurodesk, and funder data-sharing mandates |
| Pre/post ISMRM QSM consensus | Whether the 2024 ISMRM QSM consensus recommendations changed reporting practice. Uses the existing QSM corpus, so it can run first |
| Cross-subdomain comparison | Whether QSM, diffusion MRI and structural MRI differ in compliance, and why. Also tests the assumption behind using QSM as the Phase 2 anchor modality |
| Inter-rater and agent-human agreement | Reliability of human scoring, and which criteria the agent can assess reliably |

The predictor and trend analyses need applied statistics training: regression modelling, and interrupted time-series methods for the longitudinal analysis.

## Independence, ethics and data management

The project sits in the group that develops Neurodesk, and Phase 1 uses platform adoption as a candidate predictor. Findings favourable to Neurodesk would come from people with an interest in that result. Three measures address this:

- Register the Phase 1 analysis plan, including the predictor set and models, before scoring begins. The form of registration will be settled once the analysis is specified.
- Release the audit dataset openly so the analysis can be re-run independently.
- Report comparisons between self-selected groups as associational, not causal.

Phase 1 audits published literature only. The UQ HREC approval described in the progress review is for the Phase 2 consultation and Phase 3 surveys and interviews.

The FAIRness audit dataset will be stored in the project’s UQ Research Data Manager record and released openly on publication.

## Deliverables and link to Phase 2

Core deliverables (self-sufficient):

- FAIR4RS audit across QSM, diffusion and structural MRI
- Scoring agent with three-rater validation
- Agent-human disagreement analysis
- Structural predictors of compliance
- Longitudinal trend analysis
- Cross-subdomain comparison
- Pre/post ISMRM consensus test on the existing QSM corpus

Extension, if the schedule allows: a direct reproduction attempt on a subsample of audited papers.

The dataset of scores, metadata and agent-human disagreements will be published openly. Phase 2 uses the failure modes Phase 1 finds (for example poor description of outputs, missing software versions, or unavailable code) to prioritise the schema. Phase 3 can later repeat the audit on papers published after the standard’s release, using Phase 1 as the baseline.

## Open decisions

None of these are decided yet. The first two are named as open in the progress review; the rest came out of planning the checklist.

Stated as open in the progress review:

- How will the subset of the search frame be selected, and how large will it be?
- What form will registration of the analysis plan take?

To settle before scoring begins:

- How exactly will the 17 FAIR4RS criteria be adapted to the analysis as the unit?
- Will criteria be scored as met / not met, or on a graded scale?
- How will criterion scores roll up into per-principle and overall scores, and how are non-applicable criteria handled?
- What architecture and model will the scoring agent use, and how will it attempt retrieval of code and data?
- How will screening be done: one screener or two?
- How will messy metadata be coded (corresponding-author country, funder names, detecting platform use)?

To settle for validation and analysis:

- How large is the human-scored validation subset, and how is it sampled?
- Which inter-rater reliability statistic will be used?
- How is the human consensus derived (majority vote or adjudication)?
- What is the exact predictor model specification?
- How will the trend model be set up, including event dates and windows?

## Next steps

The work runs in seven stages. The full task list, with status tracking, is in the [Phase 1 FAIR4RS Audit checklist](https://claude.ai/artifact/2qA23mixXpFkCLKHQXv7RS).

1. Protocol, scope and registration: fix the unit of analysis, write the codebook, decide sampling, register the analysis plan.
2. Search and screening: per-subdomain searches in PubMed and Embase, screening, drawing the subset, metadata extraction.
3. Scoring agent: build, add the retrievability check, pilot, refine, freeze.
4. Rating and validation: three raters, inter-rater reliability, agent-human comparison per criterion.
5. Main audit: score the full subset, verify flagged papers, QC.
6. Analysis: predictors, trends, pre/post ISMRM, cross-subdomain comparison.
7. Outputs and handover: manuscript, open dataset, failure-mode summary for Phase 2.

The pre/post ISMRM consensus test does not depend on the new search, so it can start before the rest.
