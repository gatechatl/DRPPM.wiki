# Single Cell RNAseq Analysis Pipeline Generator

Pipeline for single cell RNAseq analysis. The pipeline utilizes pipeline from Seurat to perform the TSNE and hierarchical clustering and to get up-regulated genes in each cluster. Post-processing is then performed using DRPPM generated scripts to generate an interactive HTML. 

## Installation
Goto DRPPM installation instructions.

Download GSE98638 from [here](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE98638)


# Example pipeline
Step1 Pre processing the files
``` step1_filter_first_column.sh
# Remove the first column from the matrix
drppm -RemoveColumnsFromMatrix GSE98638_HCC.TCell.S5063.count.txt 0 GSE98638_HCC.TCell.S5063.count_filt1col.txt

drppm -MergeGeneName GSE98638_HCC.TCell.S5063.count_filt1col.txt MAX GSE98638_HCC.TCell.S5063.count_filt1col_max.txt

drppm -RemoveZeroCountGenes GSE98638_HCC.TCell.S5063.count_filt1col_max.txt 1 GSE98638_HCC.TCell.S5063.count_filt1col_max_zero.txt
```
# Hello

