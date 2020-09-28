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
drppm -bam2fastq  [inputFile] [output execution file]
# [inputFile] Example: bam_2col.lst 
# [output execution file] run_conversion.sh
drppm -bam2fastq bam_2col.lst run_conversion.sh
```
The program will generate shell scripts with the following code
```
samtools view -u -f 1 -F 12 example.bam -o example.bam_map_map.bam
samtools view -u -f 4 -F 264 example.bam -o example.bam_unmap_map.bam
samtools view -u -f 8 -F 260 example.bam -o example.bam_map_unmap.bam
samtools view -u -f 12 -F 256 example.bam -o example.bam_unmap_unmap.bam
samtools merge -u example.bam_unmapped.bam example.bam_unmap_map.bam example.bam_map_unmap.bam example.bam_unmap_unmap.bam
samtools sort -n example.bam_map_map.bam -O bam -o example.bam_mapped.sort.bam -T example.bam_mapped.sort.bam.tmp
samtools sort -n example.bam_unmapped.bam -O bam -o example.bam_unmapped.sort.bam -T example.bam_unmapped.sort.bam.tmp
bamToFastq -i example.bam_mapped.sort.bam -fq example.bam_mapped.1.fastq -fq2 example.bam_mapped.2.fastq
bamToFastq -i example.bam_unmapped.sort.bam -fq example.bam_unmapped.1.fastq -fq2 example.bam_unmapped.2.fastq
cat example.bam_mapped.1.fastq example.bam_unmapped.1.fastq > example.bam.R1.fastq
cat example.bam_mapped.2.fastq example.bam_unmapped.2.fastq > example.bam.R2.fastq

```
step 4 run the execution file: run_conversion.sh in the cluster.

~/RNASEQ/Tools/bsub_array_for_cmdfile.sh run_conversion.sh -M 32000
See example of run_conversion.sh here