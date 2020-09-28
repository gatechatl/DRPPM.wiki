Pipeline for generating fastq files from bam files.

## Installation
https://github.com/gatechatl/DRPPM/wiki/Installation


## Pre-requisite for St Jude Users
```
### Load samtools/1.2
module load samtools/1.2

### Load bamToFastq 
module load bedtools/2.17.0

```

## Generate a two column bam.lst file
ls [path to bam files]/*bam > bam.lst


Step1 generate a two column bam.lst
``` 
drppm -ConvertSTARBamLstTo2CoFileLst [inputFile] [outputFile]
# [inputFile]: original bam list. Example: bam.lst
# [outputFile]: output a two column bam list file. Example: bam_2col.lst

```

Step 2 view and edit the bam.lst to ensure properly named samples.

Step 3 setup script for converting bam files to fastq files.
```
drppm -bam2fastq  [inputFile] [outputFile]
# [inputFile] Example: bam_2col.lst 
# [outputFile] run_conversion.sh
drppm -bam2fastq bam_2col.lst run_conversion.sh
```
