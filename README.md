# The Metagenome of Black Band Disease

Assembly, binning and functional analysis of a nanopore metagenome from black band disease (BBD) on the coral *Acropora hyacinthus*, done for [Workshop 4](https://mb5370.bioinformatics.guide/workshop4.html) of the MB5370 Marine Genomics module.

Black band disease is a coral disease caused by a mixed microbial community, so this project asks which microbes are in a BBD sample and what they might be doing. Oxford Nanopore reads were assembled with Flye, grouped into 71 bins with MetaBAT 2 and checked for quality with CheckM. Sixteen bins passed a 15% completeness threshold, and two are over 97% complete. Bins were then classified with GTDB-Tk, annotated with Prokka and screened for metabolic pathways with MinPath. The sample contains a cyanobacterium (*Roseofilum reptotaenium_A*) and a *Halarcobacter* bin. Photosynthetic light reactions were supported in two bins, while tetrathionate reduction in the *Halarcobacter* bin rests on weak evidence.

## Analysis

1. [Assembly](https://github.com/Hariharan-Santosh1/blackband-metagenome/blob/main/01_assembly.md)
2. [Binning](https://github.com/Hariharan-Santosh1/blackband-metagenome/blob/main/02_binning.md)
3. [Bin quality](https://github.com/Hariharan-Santosh1/blackband-metagenome/blob/main/03_bin_quality.md)
4. [Taxonomy](https://github.com/Hariharan-Santosh1/blackband-metagenome/blob/main/04_taxonomy.md)
5. [Gene annotation](https://github.com/Hariharan-Santosh1/blackband-metagenome/blob/main/05_gene_annotation.md)
6. [Metabolic pathways](https://github.com/Hariharan-Santosh1/blackband-metagenome/blob/main/06_metabolic_pathways.md)

## Repository layout

Each step has a numbered RMarkdown file at the top of the repository and a folder where its commands are run.

| Step | Notes | Folder | Tool |
| --- | --- | --- | --- |
| Assembly | `01_assembly.Rmd` | `flye/` | Flye |
| Binning | `02_binning.Rmd` | `metabat/` | MetaBAT 2 |
| Bin quality | `03_bin_quality.Rmd` | `checkm/` | CheckM |
| Taxonomy | `04_taxonomy.Rmd` | `gtdbtk/` | GTDB-Tk |
| Gene annotation | `05_gene_annotation.Rmd` | `prokka/` | Prokka |
| Metabolic pathways | `06_metabolic_pathways.Rmd` | `minpath/` | MinPath |

`index.Rmd` joins all six steps into one web page. Knit it to make `index.html`. `bbd-metagenome.Rproj` is the RStudio project file. Open it first so file paths in the R chunks resolve from the top of the repository.

## Report

The full knitted report is published at [hariharan-santosh1.github.io/blackband-metagenome](https://hariharan-santosh1.github.io/blackband-metagenome/). It holds the commands, results and written answers for every step, and this repository holds the code and files behind it.

To read about the full paper, see the [Marine Genomics page on my ePortfolio](https://sites.google.com/view/hariharansantosh/marine-genomics).

## About the data

**Origin:** the input is a set of Oxford Nanopore reads (`bbd_0.1.fastq.gz`) from a black band disease sample on the coral *Acropora hyacinthus*, supplied for Workshop 4 of MB5370. This repository was generated from the JCU Bioinformatics template [JCUBioinformatics/bbd-metagenome](https://github.com/JCUBioinformatics/bbd-metagenome).

**Handling:** Nanopore reads are long but fairly error prone, so the first step joins overlapping reads into longer contigs. All commands were run on an HPC cluster through SLURM, and the raw reads were linked into the working folder rather than copied. The reads are therefore not stored in this repository.

## Workflow

1. **Assembly:** Flye (`--nano-hq --meta`) assembled the reads into contigs.
2. **Binning:** MetaBAT 2 grouped the contigs into bins using sequence composition and sequencing depth (random seed 5).
3. **Bin quality:** CheckM (`lineage_wf`) estimated completeness and contamination. Bins above 15% completeness were kept for later steps.
4. **Taxonomy:** GTDB-Tk (`classify_wf`) classified the selected bins against the Genome Taxonomy Database.
5. **Gene annotation:** Prokka predicted genes and their functions in the selected bins.
6. **Metabolic pathways:** EC numbers from the Prokka annotations were passed to MinPath to predict which pathways are present.

## Key results

| Step | Result |
| --- | --- |
| **Assembly** | Flye finished in 52 min 44 sec and produced `assembly.fasta` (67.79 MB). |
| **Binning** | MetaBAT 2 produced 71 bins covering 39,539,582 bp, using contigs of at least 2,500 bp. |
| **Bin quality** | 16 bins passed the 15% completeness threshold, including the largest contig (`contig_121`), which was extracted as its own bin. |
| **Best bins** | `contig_121` (97.62% complete, 1.64% contamination) and `metabat.32` (97.56% complete, 0.67% contamination). |
| **Taxonomy** | `metabat.26` is a cyanobacterium (family Desertifilaceae), classified as *Roseofilum reptotaenium_A*. `metabat.69` belongs to the genus *Halarcobacter* (family Arcobacteraceae) with no species assigned. |
| **Photosynthesis pathway (PWY-101)** | MinPath kept the photosynthetic light reactions pathway in `metabat.29` and `metabat.32`. `metabat.32` has all 4 enzyme families. |
| **Tetrathionate reduction (PWY-5360)** | Found only in `metabat.69`, but the evidence is weak: 1 of 3 enzyme families was found and MinPath did not keep the pathway. |

## Limitations

- Bins are putative genomes. Only the two best bins are over 90% complete.
- The 15% completeness cut-off is low, so some selected bins are partial genomes.
- Pathway predictions rest on EC numbers from automated annotation, so a pathway that MinPath does not keep should be treated as unconfirmed.

## Get in touch

| **Platform** | **Link** |
|---|---|
| **LinkedIn** | [Hariharan Santosh](https://www.linkedin.com/in/hariharan-santosh-0b350328a/) |
| **Email** | [hariharansantosh2025@gmail.com](mailto:hariharansantosh2025@gmail.com) |
| **GitHub** | [Hariharan-Santosh1](https://github.com/Hariharan-Santosh1) |

**Hari Haran** · Master of Marine Biology, James Cook University
