BBD Metagenome: Assembly
================
Hariharan Santosh
2026-12-07

## Metagenomic Assembly through Flye

### Objective

The goal of this step is to join raw sequencing reads into longer pieces
of DNA, using a tool called Flye. The reads come from Oxford Nanopore
sequencing, which produces long but fairly error prone reads. Flye finds
reads that overlap and stitches them together into contigs. A contig is
a longer, continous stretch of DNA. Longer contigs are easier to analyse
than many short and scattered reads. These contigs are the starting
point for later steps, inlcuding identifying whihc microbes are present
and studying what their genes do.

### Process

All commands were executed within the flye/ working directory. A
symbolic link was created to access the input sequencing file
(bbd_0.1.fastq.gz) without duplicating the original dataset.

``` bash
cd flye 
ln -s /pvol/data/metagenome_assembly/bbd_0.1.fastq.gz
```

A SLURM shell script (run_flye_bbd.sh) was created where the shell
script submits a Flye assembly job to the HPC system through SLURM,
allocating 12 CPU threads, 20 GB of memory and a maximum runtime of 720
minutes

``` bash
#!/bin/bash 
#SBATCH --time=720 
#SBATCH --cpus-per-task=12 --mem=20gb

echo "Starting flye bbd in \$(pwd) at \$(date)"

flye --nano-hq bbd_0.1.fastq.gz --threads 12 --out-dir bbd --meta

echo "Finished flye bbd in \$(pwd) at \$(date)"
```

It uses Flye’s high quality nanaopore mode to process the input
sequencing reads (bbd_0.1.fastq.gz) and assemble them into contigious
DNA sequences (contigs). The meta option enables metagenomic assembly as
it allows reads originating from multiple organisms to be assembled.

The SLURM job was run and monitored using

``` bash
sbatch run_flye_bbd.sh
squeue
sacct -j 603 --format=JobID,State,MaxRSS,Elapsed 
```

### Results

All the resulting assembly files are saved in the bbd folder as
assembly.fasta

| Output        | Result               |
|---------------|----------------------|
| Assembly file | `bbd/assembly.fasta` |
| File size     | 67.79 MB             |
| Job status    | COMPLETED            |
| Runtime       | 52 min 44 sec        |

We verify the Flye assembly’s presence through

``` bash
ls -l bbd/assembly.fasta
```
