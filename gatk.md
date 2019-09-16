Genome Analysis Toolkit

[Домашняя страница](https://software.broadinstitute.org/gatk/)   
[Контейнер](https://hub.docker.com/r/broadinstitute/gatk/)  

### [CollectAlignmentSummaryMetrics](https://software.broadinstitute.org/gatk/documentation/tooldocs/4.0.7.0/picard_analysis_CollectAlignmentSummaryMetrics.php)  
`
docker run -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/gatk/my_data --name gatk -it broadinstitute/gatk:latest gatk CollectAlignmentSummaryMetrics -R GCA_000001405.15_GRCh38_full_analysis_set.fna -I 102551_S18_L001.rmdup.bam -O AlignmentSummaryMetrics.txt`