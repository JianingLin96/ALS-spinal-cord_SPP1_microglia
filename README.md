# SPP1 microglia in the ALS spinal cord: analysis code

Code for the bioinformatic analyses in:

This repository contains the bulk RNA-seq and functional enrichment analyses. The snRNA-seq and spatial transcriptomic analyses are in the linked repositories.

## Analyses in this repository

| Analysis | Files | Author |
|---|---|---|
| Bulk RNA-seq, ALS spinal cord (NYGC / Target ALS) | [`20261226_NYGC_dataset_correlation_SC.Rmd`](20261226_NYGC_dataset_correlation_SC.Rmd) | Jianing Lin |
| SPP1-high vs SPP1-low microglia: volcano plots, Venn diagrams, GO/KEGG enrichment and selected genes | [`SPP1_HvsL_github_upload/`](SPP1_HvsL_github_upload/) | Jianing Lin |

The enrichment analysis starts from the differential expression tables (CSV) in the same folder,
which were generated from the spinal cord snRNA-seq data by Kuo Liao.

## Analyses in other repositories

| Analysis | Repository | Author |
|---|---|---|
| snRNA-seq, ALS spinal cord | [Coleliao/SPP1_Microglia](https://github.com/Coleliao/SPP1_Microglia) | Kuo Liao |
| snRNA-seq, ALS motor cortex | [yigitbabal/ALS_brain_snRNAseq](https://github.com/yigitbabal/ALS_brain_snRNAseq) | Yigit Koray Babal |
| Spatial transcriptomics | [Yangfan9606/ALS_SPP1_Spatial_Data_Analysis](https://github.com/Yangfan9606/ALS_SPP1_Spatial_Data_Analysis) | Yangfan Zhou |
