Genome Analysis Toolkit

[Домашняя страница](https://software.broadinstitute.org/gatk/)   
[Контейнер](https://hub.docker.com/r/broadinstitute/gatk/)  

### [ValidateSamFile]()
(https://software.broadinstitute.org/gatk/documentation/tooldocs/4.0.1.1/picard_sam_ValidateSamFile.php)
`docker run -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name gatk -it broadinstitute/gatk:latest gatk ValidateSamFile -I /data/102551_S18_L001.sorted.bam -M SUMMARY`

### [MarkDuplicates](https://software.broadinstitute.org/gatk/documentation/tooldocs/4.0.4.0/picard_sam_markduplicates_MarkDuplicates.php)
`docker run -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name gatk -it broadinstitute/gatk:latest gatk MarkDuplicates -I /data/102551_S18_L001.sorted.bam -O /data/102551_S18_L001.marked_duplicates.bam -M 102551_S18_L001.marked_dup_metrics.txt`

### [CollectAlignmentSummaryMetrics](https://software.broadinstitute.org/gatk/documentation/tooldocs/4.0.7.0/picard_analysis_CollectAlignmentSummaryMetrics.php)  
`
docker run -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name gatk -it broadinstitute/gatk:latest gatk CollectAlignmentSummaryMetrics -R /data/GCA_000001405.15_GRCh38_full_analysis_set.fna -I /data/102551_S18_L001.rmdup.bam -O /data/AlignmentSummaryMetrics.txt`

### [CollectHsMetrics](https://software.broadinstitute.org/gatk/documentation/tooldocs/4.0.5.1/picard_analysis_directed_CollectHsMetrics.php)
`
docker run -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name gatk -it broadinstitute/gatk:latest gatk CollectHsMetrics -R /data/GCA_000001405.15_GRCh38_full_analysis_set.fna -I /data/102551_S18_L001.sorted.bam -BI -O /data/HsMetrics.txt`