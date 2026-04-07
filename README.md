# VGP Genome Assembly Pipeline
**Student:** Taimoor Asad  
**Dataset:** Saccharomyces cerevisiae S288C (yeast)  
**Platform:** Galaxy (usegalaxy.org)  
**Tutorial:** [VGP Genome Assembly - GTN](https://training.galaxyproject.org/training-material/topics/assembly/tutorials/vgp_genome_assembly/tutorial.html)

---

## Pipeline Overview

This repository contains the key outputs from running the Vertebrate Genome
Project (VGP) assembly pipeline on simulated yeast HiFi reads, using Hi-C
data for phasing and scaffolding, and Bionano optical maps for hybrid
scaffolding. The pipeline produces a chromosome-level, haplotype-phased
genome assembly of Saccharomyces cerevisiae S288C.

---

## Step 1: K-mer Profiling (Meryl + GenomeScope2)

**Tools:** Meryl, GenomeScope2  
**Outputs:** `01_kmer_profiling/`

HiFi reads were decomposed into 31-mers using Meryl. The resulting k-mer
frequency histogram was analysed by GenomeScope2 to fit a statistical model
of the genome.

**Key Results:**
- Estimated genome size: ~11.7 Mb
- Ploidy: diploid

**Files:**
- `genomescope_linear_plot.png` — k-mer frequency spectrum (linear scale)
- `genomescope_log_plot.png` — k-mer frequency spectrum (log scale)
- `genomescope_transformed_linear_plot.png` — transformed linear plot
- `genomescope_transformed_log_plot.png` — transformed log plot
- `genomescope_summary.txt` — estimated genome parameters

---

## Step 2: HiFi Assembly with hifiasm (Hi-C mode)

**Tool:** hifiasm  
**Outputs:** `02_hifiasm_assembly/`

hifiasm was run in Hi-C phasing mode, producing two fully phased haplotype
assemblies (hap1 and hap2). Assembly statistics were evaluated using gfastats.

**Key Results:**

| Metric | Hap1 | Hap2 |
|---|---|---|
| # contigs (segments) | 17 | 16 |
| Total length | ~12.16 Mb | ~11.30 Mb |
| Average contig length | ~715 kb | ~706 kb |
| Contig N50 | 923 KB | 922 KB |

**Files:**
- `hap1_stats.tabular` — gfastats summary for haplotype 1
- `hap2_stats.tabular` — gfastats summary for haplotype 2
- `gfastats_hap1_hap2_contigs.tabular` — side-by-side comparison

---

## Step 3: Assembly QC (gfastats + BUSCO + Merqury)

**Tools:** BUSCO v5.8.0, Merqury  
**Outputs:** `03_assembly_qc/`

### BUSCO
Gene completeness was assessed against the Saccharomycetes_odb10 lineage
database (n=2319 BUSCOs).

| Metric | Hap1 | Hap2 |
|---|---|---|
| Complete | 94.2% | 87.3% |
| Single-copy | 90.1% | 83.9% |
| Duplicated | 4.1% | 3.4% |
| Fragmented | 4.1% | 3.7% |
| Missing | 1.6% | 9.0% |

Hap1 shows strong completeness at 94.2%. Hap2 is lower at 87.3%, which is
expected as hap2 typically captures the less complete haplotype in phased
assemblies.

### Merqury
K-mer based reference-free quality assessment:

| Assembly | QV | Completeness |
|---|---|---|
| Hap1 | 9.74 | 89.25% |
| Hap2 | +∞ | 82.96% |
| Combined | - | ~100% |

The combined completeness of ~100% confirms that together both haplotypes
capture virtually all k-mers present in the reads.

**Files:**
- `busco_hap1_summary.txt` / `busco_hap2_summary.txt` — BUSCO text reports
- `busco_hap1_image.png` / `busco_hap2_image.png` — BUSCO bar chart summaries
- `merqury_qv_stats/` — per-assembly quality value scores
- `merqury_stats/` — k-mer completeness statistics
- `merqury_plots/` — spectra-cn plots

---

## Step 4: Bionano Hybrid Scaffolding

**Tool:** Bionano Hybrid Scaffold  
**Outputs:** `04_bionano_scaffolding/`

Bionano optical maps were aligned to the hap1 contig assembly. Concordant
alignments guided joining of contigs into larger scaffolds. Conflicts between
optical and sequence data flagged potential misassemblies.

**Files:**
- `bionano_hybrid_scaffold_report.txt` — scaffolding summary report
- `bionano_agp_file.agp` — scaffold structure (contig order and orientation)
- `bionano_stats.tabular` — gfastats summary after Bionano scaffolding

---

## Step 5: Hi-C Scaffolding (YaHS + Pretext)

**Tools:** BWA-MEM, PretextMap, YaHS, Pretext Snapshot  
**Outputs:** `05_hic_scaffolding/`

Hi-C reads were aligned to the Bionano-scaffolded assembly. Contact maps
were generated with PretextMap and visualised with Pretext Snapshot before
and after YaHS scaffolding. YaHS used Hi-C contact frequencies to order and
orient scaffolds into chromosome-scale sequences.

**Files:**
- `pretext_initial/` — contact map before YaHS scaffolding
- `pretext_yahs/` — contact map after YaHS scaffolding, showing cleaner
  chromosomal blocks along the diagonal
- `yahs_final_scaffolds.agp` — final scaffold structure after Hi-C scaffolding

---

## Tools Summary

| Tool | Version | Purpose |
|---|---|---|
| Meryl | 1.3+galaxy6 | K-mer counting |
| GenomeScope2 | - | Genome profiling |
| hifiasm | - | HiFi assembly |
| gfastats | 1.3.6+galaxy0 | Assembly statistics |
| BUSCO | 5.8.0+galaxy2 | Gene completeness |
| Merqury | - | K-mer based QC |
| Bionano Hybrid Scaffold | - | Optical map scaffolding |
| YaHS | - | Hi-C scaffolding |
| PretextMap + Snapshot | - | Contact map visualisation |# vgp-genome-assembly
VGP genome assembly pipeline outputs - S. cerevisiae
