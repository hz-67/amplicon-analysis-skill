---
name: amplicon-analysis
description: "Plan, run, explore, visualize, and interpret QIIME 2/DADA2 marker-gene amplicon studies for short-read 16S or ITS data. Use for amplicon preprocessing, ASV tables, taxonomy, diversity, comparative statistics, and evidence-bounded conclusions; do not use for shotgun metagenomics or PCR amplicon library design."
---

# Amplicon Analysis

Use QIIME 2 and DADA2 as the default route for short-read 16S/ITS marker-gene
studies. MetaPhlAn is not a substitute for an amplicon pipeline: its official
documentation defines it for metagenomic shotgun sequencing.

## Load the right reference

- Read [references/official-workflow.md](references/official-workflow.md) before
  planning commands or preprocessing.
- Read [references/exploration-inference.md](references/exploration-inference.md)
  before interpreting diversity, composition, or differential abundance.
- Read [references/sources.md](references/sources.md) when checking versions,
  supported actions, or the boundary between amplicon and shotgun analyses.

## Enforce the analysis boundary

Before running commands, establish:

1. Assay: 16S, ITS, or another explicitly supported marker; target region and
   primers; single-end or paired-end reads; Illumina or another compatible
   platform.
2. Experimental design: biological question, unit of replication, treatment or
   exposure, covariates, repeated measures, batch, and expected contrast.
3. Inputs: demultiplexed FASTQ files or a documented multiplexing layout,
   sample metadata, and a sample manifest or directory layout.
4. Environment: installed QIIME 2/Rachis version and available plugins from
   `qiime info`.

Stop and ask for the missing information when assay, primers, read layout, or
experimental design is unknown. Do not infer a primer-matched classifier,
quality setting, biological replicate, or group contrast.

If the reads are shotgun or mWGS, do not run this pipeline and do not apply
MetaPhlAn to amplicons. Route the project to a shotgun-specific workflow.
PCR primer/probe design, clinical diagnosis, absolute abundance, and causal
claims are outside this skill.

## Run the workflow

1. **Freeze metadata and design.** Validate `SampleID` correspondence, group
   coding, covariates, repeated measures, missingness, and batch. Use biological
   replicates rather than sequencing technical replicates as the independent
   unit unless the question specifically concerns technical variation.
2. **Import and inspect reads.** Import according to the observed file layout,
   run `qiime demux summarize`, and inspect read counts and per-position quality.
3. **Denoise with DADA2.** Choose single- or paired-end mode from the read
   layout. Set trim/truncate values from the actual quality plots, document the
   rationale, and inspect denoising statistics. Never copy tutorial values into
   a new dataset.
4. **Build and audit the feature table.** Summarize frequencies, identify
   low-depth samples, and inspect representative sequences and ASV counts.
5. **Assign taxonomy correctly.** Use a maintained classifier matched to the
   target gene, primers/region, reference version, and QIIME 2 release. The
   deliberately constrained classifiers in the public tutorials are teaching
   artifacts, not real-project defaults.
6. **Build phylogeny and diversity when appropriate.** Use a supported QIIME 2
   phylogeny action and the installed release's diversity workflow. Select a
   sampling depth from the observed table and justify it; do not use the
   tutorial depth as a universal value.
7. **Explore and test.** Connect tables and plots to prespecified questions.
   Use alpha group tests/correlations, beta PERMANOVA and dispersion checks,
   and a suitable compositional differential-abundance method such as
   ANCOM-BC2. Model confounding, pairing, or repeated measures explicitly when
   present.
8. **Write evidence-bounded conclusions.** Report effect sizes with uncertainty
   and multiplicity-adjusted results, link every claim to outputs, and state
   resolution limits, sensitivity to filtering/depth, and alternative
   explanations.

## Operating rules

- Check every version-sensitive action with `qiime <plugin> <action> --help`.
  Use one coherent QIIME 2/Rachis release; do not combine flags from older and
  newer tutorials.
- Treat Markdown templates and placeholders as prompts for the installed CLI,
  not as evidence that a command has already run.
- Preserve raw inputs. Write new artifacts into a project output tree and keep
  exact commands, versions, parameters, and logs.
- Do not fabricate plots, statistics, q-values, tables, taxa, or conclusions.
  If a result cannot be obtained, report the missing input or failed step.
- Visualizations are exploratory until a design-appropriate model or test
  supports the stated inference.

## Required handoff

Return the exact commands and versions, an artifact-to-claim map, quality and
filtering decisions, sample/ASV/taxonomy summaries, diversity or composition
figures actually generated, statistical assumptions and diagnostics, and a
conclusion section that separates observations, associations, unresolved
questions, and out-of-scope claims.
