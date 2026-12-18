# ReproducibilityAudit

Phase 1 of a PhD project: a FAIR4RS compliance audit of published neuroimaging analyses in quantitative susceptibility mapping (QSM, the primary focus), diffusion MRI and structural segmentation. Published analyses from 2012 onwards are scored against the 17 FAIR4RS criteria (Barker et al., 2022) to assess how FAIR current practice is, how it has changed over time, which structural factors predict compliance, and whether code and data can actually be retrieved. See [docs/phase1-overview.md](docs/phase1-overview.md) for the full plan.

**Data and full-text papers are stored on the UQ R drive, not in this repository.**

## Research questions

Phase 1 answers RQ1: how FAIR is current practice in neuroimaging analysis, and what structural factors predict compliance? The audit asks three questions:

- **Is it improving?** Trend since 2012, and change around BIDS, Neurodesk and funder mandates.
- **What predicts it?** Journal, country, funder, subdomain, platform use.
- **Can you actually get it?** Whether code and data can be retrieved and run, not just whether availability is declared.

The failure modes Phase 1 finds will set the priorities for the Phase 2 workflow standard.

## Approach

- **Sources:** PubMed and Embase, with a systematic search strategy for each subdomain. Both databases support re-runnable searches with stable exports.
- **Unit of analysis:** the analysis as a whole, scored against FAIR4RS criteria adapted for that unit. Where a paper contributes software of its own, that artefact is scored separately.
- **Scoring:** a scoring agent applies the 17 criteria to each paper and flags papers for manual verification when code or repositories can't be located automatically.
- **Validation:** a subset of papers is scored independently by the agent and by three neuroimaging researchers. Agent-human agreement is reported per criterion.
- **Analyses:** predictors of compliance, change over time, a pre/post test of the 2024 ISMRM QSM consensus recommendations, and a cross-subdomain comparison.

Several protocol decisions are still open, including how the sample is drawn and how each criterion is adapted to the analysis as the unit. They are listed in the overview.

## Repository layout

| Path | Contents |
| --- | --- |
| [docs/phase1-overview.md](docs/phase1-overview.md) | Phase 1 plan: scope, criteria, scoring, validation, analyses and open decisions |
| [protocol/codebook.md](protocol/codebook.md) | Codebook template, one section per FAIR4RS criterion |

## Data and openness

Phase 1 audits published literature only. The audit dataset (scores, metadata and agent-human disagreements) will be stored in the project's UQ Research Data Manager record and released openly on publication, so the analysis can be re-run independently. The analysis plan will be registered before scoring begins.

## Reference

Barker et al. (2022). *Scientific Data*. <https://doi.org/10.1038/s41597-022-01710-x>
