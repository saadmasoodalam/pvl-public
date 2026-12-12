# Portal Virtual Laboratory: numerical verification of an exploratory electromagnetic simulation

**Saad Masood** · [ORCID 0009-0005-0796-7198](https://orcid.org/0009-0005-0796-7198)

Historical milestone: **6 September 2026**. Retrospective public report prepared 12 December 2026 (Asia/Karachi). The historical date is not the first public publication date. Archived report: https://doi.org/10.5281/zenodo.25109593.

## Abstract

Portal Virtual Laboratory (PVL) investigates computational physics and separates established numerical physics from downstream hypothesis analysis. This retrospective describes a bounded comparison of independent GetDP and FEniCSx numerical routes for a linear DC magnetostatic problem. The routes agreed within prespecified comparison limits. This is numerical agreement for the tested model, not physical validation.

## Historical result

The development repository was established on 13 August 2026 UTC. The refined cross-solver comparison was successfully executed and merged on 6 September 2026. The historical source workflow completed successfully, and the merged milestone records the following results. This retrospective inspects the retained records; it does not independently reproduce the experiment.

| Metric | Reported result | Prespecified limit | Outcome |
|---|---:|---:|---|
| Maximum five-probe absolute difference, normalized by primary GetDP five-probe peak | 1.214579% | 5.0% | Pass |
| Absolute center-probe difference, normalized by primary GetDP center magnitude | 1.786851% | 3.0% | Pass |

The comparison uses the same ordinary linear DC magnetostatic state. Differences are normalized to the primary numerical solution, not to measured physical ground truth. The detailed geometry, configuration, excitation, solver inputs and evidence package are withheld. External reproduction of this exact model is therefore not possible from this report alone.

## Scientific boundaries

No physical hardware validation, novel physical effect, portal effect, spacetime coupling, anomalous electromagnetic behavior or biological effect is demonstrated. Numerical agreement is not independent experimental validation. The hypothesis layer must not alter established-physics inputs or outputs. No biological testing is authorized.

## Review and rights

[Public research discussions](https://github.com/saadmasoodalam/pvl-public/discussions) · Confidential inquiries: dadastore.co@gmail.com.

Feedback on convergence, independent solver comparison, observable definitions, acceptance criteria and evidence retention is welcome. Copyright © 2026 Saad Masood. Public research documentation is licensed under CC BY-NC-ND 4.0 (https://creativecommons.org/licenses/by-nc-nd/4.0/). All rights not expressly granted are reserved. Confidential laboratory designs, unpublished research, private implementations and patent rights are not licensed. Third-party materials retain their applicable licenses. Not independently peer reviewed.
