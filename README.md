# Ecoli-AMR-Genome-Analysis

Comparative screening of antimicrobial resistance (AMR)-associated genes in eight complete *Escherichia coli* genome assemblies using CARD/RGI.

> **Important:** This is an independent, computational portfolio project using public data. It is **not** a clinical test. A gene detected in a genome does not show that the isolate is resistant. No antimicrobial susceptibility data were used.

## Summary

Eight complete *E. coli* genomes from NCBI RefSeq were checked for assembly quality (QUAST) and screened for AMR-associated genes and mutation models (CARD/RGI). The detected genes were compared across isolates using a gene-by-isolate presence/absence matrix.

## Research question

Which known AMR-associated genes are detected in a selected set of *E. coli* genome assemblies, and how do the detected gene profiles differ between isolates?

## Objectives

- Select a small, documented set of *E. coli* assemblies from NCBI.
- Record accessions and metadata so the dataset can be reproduced.
- Assess assembly statistics and note data-quality limitations.
- Screen the assemblies with one primary AMR tool (CARD/RGI).
- Build a gene-by-isolate presence/absence matrix and figures.
- Discuss what the results can and cannot show.

## Data

Genomes were selected on the NCBI Datasets Genome page with these filters: assembly level **Complete**, **RefSeq** annotation, atypical genomes and metagenome-assembled genomes excluded. Eight well-known strains were then chosen from the results. They come from different strains and pathotypes, so the comparison is **exploratory**. Data were downloaded on **03-12-2026**.

| Sample | Assembly accession | Strain / isolate | BioSample | BioProject | Source (as reported) |
|---|---|---|---|---|---|
| EC01 | GCF_000005845.2 | K-12 substr. MG1655 | SAMN02604091 | PRJNA225 | not reported |
| EC02 | GCF_000008865.2 | O157:H7 str. Sakai | SAMN01911278 | PRJNA226 | human intestinal microflora; 1996; Japan (Sakai City, Osaka) |
| EC03 | GCF_000013265.1 | UTI89 | SAMN00000110 | PRJNA16259 | not reported |
| EC04 | GCF_000210475.1 | ETEC H10407 | SAMEA2272237 | PRJEA42749 | not reported |
| EC05 | GCF_000010385.1 | SE11 | SAMD00061087 | PRJNA18057 | not reported |
| EC06 | GCF_000019645.1 | SMS-3-5 | SAMN02604066 | PRJNA19469 | not reported |
| EC07 | GCF_002853715.1 | 14EC020 | SAMN07807401 | PRJNA414689 | clinical patient; 2014; China; single-cell sample |
| EC08 | GCF_003018455.1 | 97-3250 | SAMN08638904 | PRJNA218110 | stool (*Homo sapiens*); 1997-08; USA; serotype O26:H11 |

Source information is reported for only 3 of the 8 isolates. Missing values are marked "not reported" and were not inferred. Full metadata: [`metadata/metadata.csv`](metadata/metadata.csv).

## Methods

| Step | Tool and settings |
|---|---|
| Assembly quality | QUAST 5.3.0+galaxy3 on usegalaxy.org (run 03-12-2026). Genome mode, no reference genome, minimum contig length 500 bp. Gene prediction, rRNA finding and BUSCO were not run. |
| AMR detection | CARD web portal, **RGI 6.0.5, CARD 4.0.2** (versions shown on the portal). Nucleotide input, "complete genomes / high quality assemblies" option, Perfect and Strict hits only. Run in December 2026. EC01 was run twice with identical results. |
| Project detection rule | A gene or model counts as detected if RGI reports a **Perfect** hit, or a **Strict** hit with identity of **at least 90%**. Strict hits below 90% (for example vanG, ArnT, and the *Haemophilus influenzae* PBP3 model) are kept in the hit table but excluded from the matrix. |
| Counting | The matrix counts each gene or model once per isolate, even if RGI reports it more than once. |
| Figures | Python (matplotlib). |

The raw RGI and QUAST outputs are kept unchanged in `raw_outputs/`.

## Results

### Assembly quality

| Sample | Total length (bp) | Contigs | N50 (bp) | GC (%) |
|---|---|---|---|---|
| EC01 | 4,641,652 | 1 | 4,641,652 | 50.79 |
| EC02 | 5,594,605 | 3 | 5,498,578 | 50.48 |
| EC03 | 5,179,971 | 2 | 5,065,741 | 50.61 |
| EC04 | 5,325,888 | 5 | 5,153,435 | 50.69 |
| EC05 | 5,155,626 | 7 | 4,887,515 | 50.74 |
| EC06 | 5,215,377 | 5 | 5,068,389 | 50.49 |
| EC07 | 5,145,882 | 3 | 4,914,884 | 50.70 |
| EC08 | 6,156,163 | 3 | 5,942,969 | 50.58 |

All assemblies are at complete level with 1 to 7 contigs, so none were excluded.

### AMR-associated features detected (CARD/RGI)

| Sample | Total RGI hits | Hits passing the rule | Unique genes/models in matrix | Acquired-type genes* |
|---|---|---|---|---|
| EC01 | 52 | 46 | 45 | 0 |
| EC02 | 51 | 45 | 44 | 0 |
| EC03 | 55 | 48 | 47 | 0 |
| EC04 | 51 | 45 | 44 | 0 |
| EC05 | 55 | 49 | 47 | 1 |
| EC06 | 65 | 59 | 58 | 9 |
| EC07 | 66 | 60 | 59 | 10 |
| EC08 | 58 | 52 | 51 | 6 |

\*"Acquired-type" is a grouping made in this project (genes usually described as mobile-associated), not a CARD output. Check each gene in CARD and the literature before using it.

![Genes per isolate](figures/Fig1_genes_per_isolate.png)

![Genes that differ between isolates](figures/Fig3_heatmap_variable_genes.png)

The full 69-gene heatmap is in [`figures/Fig2_gene_presence_absence_heatmap_all.png`](figures/Fig2_gene_presence_absence_heatmap_all.png).

### Main observations

- **69 genes/models** were detected in total under the project rule. **40** were found in all 8 isolates and **29** varied between isolates.
- The 40 shared features are mostly chromosomal efflux pumps and regulators (for example acrB, mdtA, emrA, marA). These were also detected in the K-12 laboratory strain, so they should not be read as acquired resistance.
- **Acquired-type genes** were not detected in EC01 to EC04, one was detected in EC05 (tet(C)), and 9, 10 and 6 were detected in EC06, EC07 and EC08.
- **EC06, EC07 and EC08 share** TEM-1, sul2, tet(A), APH(3')-Ia, APH(3'')-Ib and APH(6)-Id.
- **Isolate-specific examples:** aadA2 and catII (EC06); MCR-1.1, sul3 and AAC(3)-IId (EC07).
- **Point-mutation models:** an EF-Tu model was detected in all 8 isolates. gyrA and parC models were detected in EC06, and a gyrA model in EC07 (exact substitutions are in the `SNPs_in_Best_Hit_ARO` column of the hit table).
- In EC06 to EC08 the acquired-type genes were reported on contigs other than the main chromosome. They may be plasmid-borne, but **this was not tested**.

## Limitations

- Only 8 genomes, from different strains and sources. Source metadata exist for 3 of 8. The comparison is exploratory.
- Gene presence does not show expression or phenotypic resistance. No susceptibility test data were used.
- "Not detected" means not detected under these settings, not proof of absence.
- The 90% identity threshold for Strict hits was chosen for this project, and CARD is updated regularly, so results can change between releases.
- The "complete genomes" RGI option may handle contigs under 20 kb differently from the small-plasmid option.
- EC07 comes from a single-cell sample.
- CARD names such as EC-5, EC-8, EC-14 and EC-15 may be variants of the same chromosomal ampC gene, so they are not interpreted as isolate-specific acquisitions.
- The "acquired-type" grouping is subjective.

## Repository structure

```
Ecoli-AMR-Genome-Analysis/
├── README.md
├── metadata/
│   └── metadata.csv
├── results/
│   ├── assembly_quality.csv
│   ├── amr_gene_summary.csv
│   ├── gene_presence_absence_matrix.csv
│   └── amr_results.xlsx
├── raw_outputs/
│   ├── quast/
│   └── rgi/
├── figures/
│   ├── Fig1_genes_per_isolate.png
│   ├── Fig2_gene_presence_absence_heatmap_all.png
│   └── Fig3_heatmap_variable_genes.png
└── report/
    └── final_report.pdf
```

Genome FASTA files are not included. Download them from NCBI using the accessions above.

## How to reproduce

1. Download the eight assemblies from NCBI Datasets using the accessions in the Data table.
2. Run QUAST (5.3.0+galaxy3) on usegalaxy.org with the settings in Methods.
3. Run each FASTA file on the CARD RGI web portal with the same settings. Record the RGI and CARD versions shown on the page.
4. Apply the detection rule, then build the gene-by-isolate matrix and figures.

## References

1. Murray CJL, et al. Global burden of bacterial antimicrobial resistance in 2019: a systematic analysis. *Lancet* 2022;399(10325):629-655. doi:10.1016/S0140-6736(21)02724-0
2. Alcock BP, et al. CARD 2023: expanded curation, support for machine learning, and resistome prediction at the Comprehensive Antibiotic Resistance Database. *Nucleic Acids Res* 2023;51(D1):D690-D699. doi:10.1093/nar/gkac920
3. Gurevich A, Saveliev V, Vyahhi N, Tesler G. QUAST: quality assessment tool for genome assemblies. *Bioinformatics* 2013;29(8):1072-1075. doi:10.1093/bioinformatics/btt086
4. The Galaxy Community. The Galaxy platform for accessible, reproducible and collaborative biomedical analyses: 2022 update. *Nucleic Acids Res* 2022;50(W1):W345-W351. doi:10.1093/nar/gkac247
5. Liu YY, et al. Emergence of plasmid-mediated colistin resistance mechanism MCR-1 in animals and human beings in China: a microbiological and molecular biological study. *Lancet Infect Dis* 2016;16(2):161-168. doi:10.1016/S1473-3099(15)00424-7
6. van der Putten BCL, et al. Quantifying the contribution of four resistance mechanisms to ciprofloxacin MIC in *Escherichia coli*: a systematic review. *J Antimicrob Chemother* 2019;74(2):298-310. doi:10.1093/jac/dky417

## Acknowledgements

This project was done independently, with guidance from an AI assistant for planning, analysis support and drafting.
