Generates length for different gene features.

```
drppm -GTFAnnotateGeneLength [Gencode gtfFile] [transcript Output] [geneID Output] [geneName Output] [geneName transcriptlen Output]
Gencode gtfFile: GTF File downloadable from https://www.gencodegenes.org/human/
transcript Output: transcript id length
geneID Output: geneID length
geneName Output: geneSymbol length
geneName transcriptlen Output: geneSymbol and Transcript id length.

Example
drppm -GTFAnnotateGeneLength /research/rgs01/applications/hpcf/authorized_apps/cab/Automation/REF/Homo_sapiens/Gencode_ERCC92/r31/gencode.v31.primary_assembly.annotation.gtf gencode.v31.primary_assembly.annotation_transcript_length.txt gencode.v31.primary_assembly.annotation_geneID_length.txt gencode.v31.primary_assembly.annotation_geneSymbol_length.txt gencode.v31.primary_assembly.annotation_geneSymbolTranscript_length.txt
```