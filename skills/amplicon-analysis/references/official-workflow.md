# Official QIIME 2 amplicon workflow

This reference translates current official QIIME 2 tutorials into reusable
patterns. It does not freeze tutorial-specific quality values or classifier
choices into defaults.

## 1. Metadata audit

The official Moving Pictures tutorial begins by tabulating metadata:

```bash
qiime metadata tabulate \
  --m-input-file sample-metadata.tsv \
  --o-visualization sample-metadata-viz.qzv
```

Before continuing, confirm that every biological sample occurs once in metadata,
that the group/covariate columns match the analysis plan, and that repeated
samples are linked to the correct subject or cluster.

## 2. Import and read inspection

Use the import format that matches the actual sequencing delivery. The Cancer
Intervention tutorial's current official example for a CASAVA paired-end
directory is:

```bash
qiime tools import \
  --type 'SampleData[PairedEndSequencesWithQuality]' \
  --input-format CasavaOneEightSingleLanePerSampleDirFmt \
  --input-path data_to_import \
  --output-path demultiplexed-sequences.qza
```

For another delivery layout, inspect the official importing guide and
`qiime tools import --help`; do not relabel files merely to imitate CASAVA.

Inspect the imported reads in QIIME 2 View:

```bash
qiime demux summarize \
  --i-data demultiplexed-sequences.qza \
  --o-visualization demultiplexed-sequences-summ.qzv
```

Use the observed read-count distribution and interactive quality plots to
decide whether samples need follow-up and where forward/reverse quality
degrades. Record the evidence for each trim/truncate choice.

## 3. DADA2 denoising

Choose paired-end or single-end according to the data, not convenience. The
official paired-end action has the following interface; parameters shown as
angle-bracket placeholders must be replaced from the observed quality plots:

```bash
qiime dada2 denoise-paired \
  --i-demultiplexed-seqs demux.qza \
  --p-trim-left-f <BASES> \
  --p-trim-left-r <BASES> \
  --p-trunc-len-f <LENGTH> \
  --p-trunc-len-r <LENGTH> \
  --o-table table.qza \
  --o-representative-sequences rep-seqs.qza \
  --o-denoising-stats denoising-stats.qza
```

The current Cancer Intervention example also writes
`--o-base-transition-stats`; include it when the installed action exposes it.
The Moving Pictures single-end example uses `qiime dada2 denoise-single` with
`--p-trim-left` and `--p-trunc-len`.

Audit denoising rather than treating the table as automatically acceptable:

```bash
qiime metadata tabulate \
  --m-input-file denoising-stats.qza \
  --o-visualization denoising-stats.qzv

qiime feature-table summarize \
  --i-table table.qza \
  --m-metadata-file sample-metadata.tsv \
  --o-summary table.qzv

qiime feature-table tabulate-seqs \
  --i-data rep-seqs.qza \
  --o-visualization rep-seqs.qzv
```

Inspect input, filtered, denoised, merged, and non-chimeric counts where
applicable. Diagnose large losses from the quality plots and DADA2 log rather
than selecting parameters by repeatedly optimizing downstream significance.

## 4. Taxonomy

Use a maintained, pre-trained classifier from the official QIIME 2 Library
whenever one matches the gene region, primer set, reference version, and
installed QIIME 2 release. If training is necessary, follow the current
q2-feature-classifier/RESCRIPt instructions and record reference source,
version, region extraction, primers, and training parameters.

Apply a verified classifier:

```bash
qiime feature-classifier classify-sklearn \
  --i-classifier <primer-and-region-matched-classifier.qza> \
  --i-reads rep-seqs.qza \
  --o-classification taxonomy.qza
```

Generate official visualizations:

```bash
qiime metadata tabulate \
  --m-input-file taxonomy.qza \
  --o-visualization taxonomy.qzv

qiime taxa barplot \
  --i-table table.qza \
  --i-taxonomy taxonomy.qza \
  --m-metadata-file sample-metadata.tsv \
  --o-visualization taxa-bar-plots.qzv
```

Treat confidence and taxonomic resolution as results, not errors to conceal.
Do not turn genus-level assignments into species-level claims. Do not reuse the
tutorial's reduced-memory "suboptimal" classifier for a real study.

## 5. Phylogeny and diversity

For 16S data, use the phylogeny workflow supported by the installed release.
Older official tutorials use:

```bash
qiime phylogeny align-to-tree-mafft-fasttree \
  --i-sequences rep-seqs.qza \
  --o-alignment aligned-rep-seqs.qza \
  --o-masked-alignment masked-aligned-rep-seqs.qza \
  --o-tree unrooted-tree.qza \
  --o-rooted-tree rooted-tree.qza
```

Current releases may expose newer official workflows such as `qiime boots
core-metrics`. Inspect `qiime info`, the current tutorial, and the installed
command's `--help`; use the action for the installed release rather than mixing
syntax.

Select an even-sampling depth from the actual feature-table summary. Preserve
an unrarefied table for methods that require one, such as ANCOM-BC2. Run the
installed release's core diversity workflow and inspect which samples/ASVs
remain at the chosen depth.

Alpha and beta group significance follow the official `q2-diversity` actions.
For categorical alpha comparisons:

```bash
qiime diversity alpha-group-significance \
  --i-alpha-diversity <metric-vector.qza> \
  --m-metadata-file sample-metadata.tsv \
  --o-visualization <alpha-significance.qzv>
```

For a categorical beta comparison, call `qiime diversity
beta-group-significance` with the chosen distance matrix and metadata column.
Run PERMANOVA for association and PERMDISP for heterogeneity using the methods
supported by the installed action, then interpret both together. If the design
contains covariates or repeated measures, a one-way tutorial test is
insufficient; use a formula-based action when available and verify whether it
supports the required design.

## 6. Differential abundance

ANCOM-BC2, exposed through `q2-composition`, is the current official
compositional differential-abundance example in the QIIME 2 tutorials. Use the
unrarefied feature table and a model that includes relevant covariates, batch,
or repeated-measures structure.

Do not paste a historical ANCOM-BC2 command without checking:

1. the current official tutorial for the installed release;
2. `qiime composition ancombc2 --help`;
3. the formula, reference level, random effects or structural-zero options
   supported by that version.

Report adjusted q-values, effect sizes, sensitivity to pseudo-count/zero
handling, and filtering decisions. If the design or sample size cannot support
the requested adjusted model, say so rather than falling back to an
unadjusted test on relative abundances and presenting it as equivalent.

## 7. Reproducibility record

For every run preserve:

- QIIME 2/Rachis/plugin versions and database/classifier provenance;
- immutable metadata and checksums;
- exact commands, parameter rationale, logs, and output artifacts;
- DADA2 loss diagnostics and the final sample/feature inclusion list;
- the sampling-depth rule and sensitivity analyses;
- model formulas, reference levels, multiple-testing adjustment, and diagnostics.
