# CA_Onchidoris

Code accompanying the article:

> Nikitenko E.D., Domracheva M.M., Koroleva A.S., Borisenko I.E., Kremnyov S.V., Vortsepneva E.V. *Carbonic anhydrases in spiculogenesis of the nudibranch* Onchidoris muricata. (in preparation)

The repository contains the differential expression analysis of carbonic anhydrase (CA) and CA-related protein (CARP) candidate genes across three size groups of the dorid nudibranch *Onchidoris muricata*, which correspond to successive stages of spicule complex maturation.

## Contents

| File | Description |
|---|---|
| `DESeq2_analysis.Rmd` | Import of RSEM quantifications, differential expression analysis (DESeq2), quality control plots and figures for the CA candidates |

Input data are not included in the repository.

## Input data

RNA-seq reads and the transcriptome assembly were published previously (Nikitenko et al., 2024; NCBI BioProject [PRJNA1033054](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1033054)). Reads were mapped to the assembly with Bowtie2 v2.4.4, and abundances were estimated with RSEM v1.3.3 using Trinity v2.15.1 utilities.

## Samples

Nine libraries were sequenced: three size groups with three biological replicates each.

| Size group | Body length | Libraries |
|---|---|---|
| size1 | 0.1–1 mm | size1_rep1, size1_rep2, size1_rep3 |
| size2 | 1–4 mm | size2_rep1, size2_rep2, size2_rep3 |
| size3 | 4–12 mm | size3_rep1, size3_rep2, size3_rep3 |

Library size3_rep1 was sequenced in a separate batch, so batch is included in the model. Libraries size1_rep2 and size2_rep1 clustered with other size groups on the PCA and were excluded. Seven libraries were used in the analysis.

## CA candidates

Nine α-CA family candidates were identified in the transcriptome. The table links the names used in the article to the Trinity gene IDs used in the code.

| Name in the article | Trinity gene ID | Type |
|---|---|---|
| Omu_CA_spic | Omu_10206_c0_g1 | CA |
| Omu_CA1 | Omu_16093_c1_g1 | CA |
| Omu_CA2 | Omu_2728_c0_g1 | CA |
| Omu_CA3 | Omu_74390_c0_g1 | CA |
| Omu_CA4 | Omu_9035_c0_g1 | CA |
| Omu_CARP_spic | Omu_17521_46669_merged (Omu_17521_c0_g1 + Omu_46669_c0_g1) | CARP (CARP8-type) |
| Omu_CARP1 | Omu_1545_c3_g1 | CARP (CARP10/11-type) |
| Omu_CARP2 | Omu_161852_c0_g1 | CARP (CARP10/11-type) |
| Omu_CARP3 | Omu_65196_c0_g1 | CARP (CARP10/11-type) |

Omu_17521 and Omu_46669 encode identical proteins, so their counts are summed and treated as a single gene (see Analysis). Omu_CA_spic and Omu_CARP_spic were studied by whole-mount in situ hybridization. Omu_CARP2 (Omu_161852_c0_g1) did not pass the count filter and is not included in the expression analysis.

## Analysis

1. Gene-level counts are imported from RSEM with `tximport`.
2. Omu_17521_c0_g1 and Omu_46669_c0_g1 encode identical proteins and are merged into a single gene, `Omu_17521_46669_merged`. Counts and TPM are summed, and effective lengths are averaged with counts as weights.
3. Genes with at least 10 reads in at least two samples are kept. Two is the size of the smallest group.
4. Differential expression is tested with DESeq2 using the design `~ batch + condition`. Size groups are compared pairwise with the Wald test. Genes with Benjamini–Hochberg-adjusted p ≤ 0.05 are considered differentially expressed.
5. Log2 fold changes are shrunk with `ashr`.
6. For visualization only, the batch effect is removed from variance-stabilized counts with `limma::removeBatchEffect`. This affects PCA and heatmaps but not the statistical test.
7. Expression of the CA candidates is shown as a heatmap and a dot plot. Candidates without an ORF of at least 100 amino acids (Omu_130733_c0_g1 and Omu_16562_c0_g1) and candidates that did not pass the count filter are not shown. In the heatmap, color shows row-centered VST values and numbers show TPM, so cells with the same rounded TPM can differ in color. In the dot plot, color shows log2FC and size shows −log10(padj). Genes used for in situ hybridization probes are shown in bold.

## Requirements

R v4.6.1 with the following packages:

- Bioconductor: DESeq2 v1.52.0, tximport v1.40.0, limma v3.68.4, EnhancedVolcano
- CRAN: ashr v2.2-63, pheatmap, ggplot2, ggrepel, ggVennDiagram, VennDiagram, gplots, matrixStats, readr, dplyr, tidyr, tibble, purrr, rmarkdown

```r
install.packages(c("ashr", "pheatmap", "ggplot2", "ggrepel", "ggVennDiagram",
                   "VennDiagram", "gplots", "matrixStats", "readr", "dplyr",
                   "tidyr", "tibble", "purrr", "rmarkdown", "BiocManager"))
BiocManager::install(c("DESeq2", "tximport", "limma", "EnhancedVolcano"))
```

## Citation

If you use this code or data, please cite the associated manuscript (citation details to be added upon publication).

## Contacts

* email: [m.domracheva2000@yandex.ru](mailto:m.domracheva2000@yandex.ru)
* GitHub: [@avedomra](https://github.com/avedomra)
* ResearchGate: [Maria Domracheva](https://www.researchgate.net/profile/Maria-Domracheva)
