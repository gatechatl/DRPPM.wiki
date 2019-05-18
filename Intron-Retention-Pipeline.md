# Intron Retention Pipeline

drppm -IntronRetentionPipelineWrapper bam.lst /rgs01/resgen/dev/wc/tshaw/REFERENCE/CONFIG/mm19_IntronRetention.config 101 JunminPeng_N40K

Generates the following code:
drppm -Bam2Bed SJMMNORM062825_G1_PCC19_mCN_Vec_D3_1.bam.lst>SJMMNORM062825_G1_PCC19_mCN_Vec_D3_1.sh
drppm -IntersectBed SJMMNORM062825_G1_PCC19_mCN_Vec_D3_1.bam.lst /rgs01/resgen/dev/wc/tshaw/REFERENCE/BED/mm9/Mouse_UCSC_Intron_only.bed /rgs01/resgen/dev/wc/tshaw/REFERENCE/BED/mm9/Mouse_UCSC_Exon.bed /rgs01/resgen/dev/wc/tshaw/REFERENCE/BED/mm9/Mouse_UCSC_Gene.bed>>SJMMNORM062825_G1_PCC19_mCN_Vec_D3_1.sh
drppm -CountNumUniqReadsScript SJMMNORM062825_G1_PCC19_mCN_Vec_D3_1.bam.lst>>SJMMNORM062825_G1_PCC19_mCN_Vec_D3_1.sh
echo 'drppm -IntronMappingPercentageSummary SJMMNORM062825_G1_PCC19_mCN_Vec_D3_1.bam.lst SJMMNORM062825_G1_PCC19_mCN_Vec_D3_1_intron_summary.txt' >> SJMMNORM062825_G1_PCC19_mCN_Vec_D3_1.sh
drppm -FilterBEDReadsScript SJMMNORM062825_G1_PCC19_mCN_Vec_D3_1.bam.lst 101 >> SJMMNORM062825_G1_PCC19_mCN_Vec_D3_1.sh
drppm -CalculateCoverageBed SJMMNORM062825_G1_PCC19_mCN_Vec_D3_1.bam.lst /rgs01/resgen/dev/wc/tshaw/REFERENCE/BED/mm9/Mouse_UCSC_Intron_only.bed /rgs01/resgen/dev/wc/tshaw/REFERENCE/BED/mm9/Mouse_UCSC_Exon.bed >> SJMMNORM062825_G1_PCC19_mCN_Vec_D3_1.sh
drppm -CalculateSplicingDeficiencyScript SJMMNORM062825_G1_PCC19_mCN_Vec_D3_1.bam.lst /rgs01/resgen/dev/wc/tshaw/REFERENCE/BED/mm9/Mouse_UCSC_Intron_only.bed /rgs01/resgen/dev/wc/tshaw/REFERENCE/BED/mm9/Mouse_UCSC_Exon.bed >> SJMMNORM062825_G1_PCC19_mCN_Vec_D3_1.sh

