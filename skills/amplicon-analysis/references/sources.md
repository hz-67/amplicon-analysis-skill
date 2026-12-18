# Primary sources and scope boundary

Verified on 2026-12-18. QIIME 2 documentation changes with releases; inspect
the installed version before adapting a command.

## QIIME 2 amplicon sources

- QIIME 2 documentation home and current tutorial index:
  <https://docs.qiime2.org/en/stable/>
- Moving Pictures: single-end 16S from demultiplexing/DADA2 through diversity,
  taxonomy, and statistics:
  <https://docs.qiime2.org/en/stable/tutorials/moving-pictures/>
- Cancer Intervention: metadata, importing, paired-end DADA2, taxonomy,
  filtering, phylogeny, diversity, and longitudinal analysis:
  <https://docs.qiime2.org/en/stable/tutorials/cancer-intervention/>
- Gut-to-soil: marker-gene analysis, taxonomic annotation, diversity, and
  ANCOM-BC2:
  <https://docs.qiime2.org/en/stable/tutorials/gut-to-soil/>
- q2-composition reference, including `ancombc2`:
  <https://docs.qiime2.org/en/stable/references/plugins/composition/>
- q2-diversity reference:
  <https://docs.qiime2.org/en/stable/references/plugins/diversity/>
- Official pre-trained classifiers:
  <https://library.qiime2.org/data-resources>
- q2-feature-classifier:
  <https://library.qiime2.org/plugins/qiime2/q2-feature-classifier/overview>

The Cancer Intervention and Gut-to-soil tutorials intentionally train reduced
or older teaching classifiers so examples run on personal computers. The
tutorials explicitly warn that those classifiers should not be used as a
real-world default.

## Why MetaPhlAn is excluded

MetaPhlAn's official documentation describes species-level profiling of
metagenomic shotgun sequencing data. The local clone used during skill design
is under
`C:\Users\lenovo\.codex\sources\MetaPhlAn.wiki`; its current 4.3 page states
that scope in its first sentence:

<https://github.com/biobakery/MetaPhlAn/wiki/MetaPhlAn-4.3>

MetaPhlAn marker genes are database markers recruited from shotgun reads.
They are not PCR-amplified 16S/ITS ASVs. Applying MetaPhlAn to amplicon FASTQ
would change the assay interpretation and is forbidden by this skill.

## Version rule

Commands in this skill are templates based on official examples. Before running
them:

1. run `qiime info`;
2. read the matching tutorial version;
3. run `qiime <plugin> <action> --help`;
4. adapt only placeholders supported by the installed interface;
5. retain the exact command in the analysis record.
