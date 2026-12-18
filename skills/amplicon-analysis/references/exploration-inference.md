# Exploration, visualization, and evidence-bounded conclusions

## Separate three activities

**Inspect:** metadata, read counts, quality profiles, denoising losses,
denoising statistics, feature counts, taxonomy confidence, and sample
inclusion.

**Explore:** taxa bar plots, alpha/beta ordinations, distance heatmaps, group
diversity plots, and prevalence/abundance patterns. Use these to identify
patterns and check assumptions. Exploration alone does not establish an
association.

**Infer:** test prespecified contrasts with a method matched to the sampling
design and data properties. Use multiplicity-adjusted results and effect
sizes, not only p-values.

## Core questions and acceptable methods

| Question | Official starting point | Interpretation guardrail |
| --- | --- | --- |
| Is within-sample diversity associated with a group? | `diversity alpha-group-significance` | Report metric, group sizes, effect size, and adjustment. |
| Is diversity correlated with a continuous variable? | `diversity alpha-correlation` | Inspect nonlinearity, range, outliers, and confounding. |
| Do community distances differ by group? | `diversity beta-group-significance` PERMANOVA plus PERMDISP | A significant PERMANOVA can reflect unequal dispersion; inspect both. |
| Which taxa differ between groups? | `composition ancombc2` or another justified compositional method | Use an appropriate model and covariates; never infer from a relative-abundance bar plot alone. |
| Is a pattern robust to processing choices? | Sensitivity analyses | Recheck depth, prevalence/abundance filtering, pseudo-count or zero handling, and classifier uncertainty where relevant. |

## Design traps

- Multiple timepoints from one subject are not independent samples. Include
  subject structure or use an approved repeated-measures/longitudinal method.
- Batch, DNA extraction, sequencing run, and library variables can confound
  group. Prefer designs with replication and check whether models can include
  these variables.
- A one-way PERMANOVA does not adjust for covariates. Use formula-based ADONIS
  or another justified model when available.
- Low-depth samples distort diversity and ordinations. Decide inclusion from
  quality/read-count evidence before testing biological hypotheses.
- ANCOM-BC2 is not a license to ignore study design. Its output depends on the
  supplied fixed/random effects, reference levels, filtering, and zero model.
- More ASVs are not automatically better biological resolution. 16S/ITS
  assignment cannot distinguish taxa that share the amplified region.

## Claims the skill may support

Write a conclusion only when the design, preprocessing, test, and diagnostics
support it. A defensible pattern is:

> In the preregistered contrast [A versus B], [diversity/composition/taxon X]
> differed after [model/adjustment], with [effect estimate and uncertainty].
> The result was [robust/not robust] to [prespecified sensitivity checks].

Separate the result into:

1. **Descriptive observation:** what the QC, tables, and plots show.
2. **Association:** what a design-appropriate analysis estimates, including
   uncertainty and adjusted results.
3. **Limitation:** resolution, confounding, low replication, batch, classifier,
   or design restrictions.
4. **Next hypothesis:** an explicitly speculative follow-up, not a finding.

Do not claim causation, absolute abundance, functional activity, viable cells,
strain identity, or species presence beyond the marker-gene resolution from
relative amplicon profiles alone.

## Required visual evidence

Generate figures from real analysis artifacts and keep the source artifact and
command beside each figure:

- sample-depth and quality summaries;
- DADA2 input-to-nonchimeric loss summary;
- taxonomy bar plot at a stated rank with unclassified taxa retained;
- alpha diversity by group with sample points;
- beta ordination labelled by reported metadata variables;
- PERMANOVA/PERMDISP result table;
- effect-size table for any claimed differential features.

Do not add decorative dashboards or synthetic "example results." If no analysis
has run, show workflow documentation or an official example explicitly marked
as documentation, not as the user's findings.
