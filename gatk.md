Genome Analysis Toolkit

[Домашняя страница](https://software.broadinstitute.org/gatk/)   
[Контейнер](https://hub.docker.com/r/broadinstitute/gatk/)  

### [ValidateSamFile](https://software.broadinstitute.org/gatk/documentation/tooldocs/4.0.1.1/picard_sam_ValidateSamFile.php)
`docker run -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name gatk -it broadinstitute/gatk:latest gatk ValidateSamFile -R /data/GCA_000001405.15_GRCh38_full_analysis_set.fna -I /data/102551_S18_L001.sorted.bam -M SUMMARY > 102551_S18_L001.sorted.ValidateSamFile.log`

	Error Type	                  Count
	ERROR:MATE_NOT_FOUND	          970496
	ERROR:MISSING_READ_GROUP	  1
	WARNING:RECORD_MISSING_READ_GROUP 235534106


### [MarkDuplicates](https://software.broadinstitute.org/gatk/documentation/tooldocs/4.0.4.0/picard_sam_markduplicates_MarkDuplicates.php)
`docker run -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name gatk -it broadinstitute/gatk:latest gatk MarkDuplicates -I /data/102551_S18_L001.sorted.bam -O /data/102551_S18_L001.srt.rd.bam --REMOVE_DUPLICATES -M 102551_S18_L001.srt.rd.MarkDuplicatesMetrics.txt > 102551_S18_L001.sorted.MarkDuplicates.log`

	INFO	2019-09-17 06:51:24	MarkDuplicates	Marking 14451859 records as duplicates.
	INFO	2019-09-17 06:51:24	MarkDuplicates	Found 1440358 optical duplicate clusters.

### [AddOrReplaceReadGroups](https://software.broadinstitute.org/gatk/documentation/tooldocs/4.0.0.0/picard_sam_AddOrReplaceReadGroups.php)
`docker run -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name gatk -it broadinstitute/gatk:latest gatk AddOrReplaceReadGroups -I /data/102551_S18_L001.srt.rd.bam -O /data/102551_S18_L001.srt.rd.rg.bam --RGDT 05-08-2019 --RGID 10255-1 --RGSM 10255-1 --RGLB "TruSeq DNA PCR-Free" --RGPL Illumina --RGPM "NovaSeq 6000" --RGPU A00175 > 102551_S18_L001.srt.rd.AddOrReplaceReadGroups.log`


    Error Type           Count
    ERROR:MATE_NOT_FOUND 663303


### [FixMateInformation](https://software.broadinstitute.org/gatk/documentation/tooldocs/4.0.8.1/picard_sam_FixMateInformation.php)
`docker run -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name gatk -it broadinstitute/gatk:latest gatk FixMateInformation -I /data/102551_S18_L001.srt.rd.rg.bam -O /data/102551_S18_L001.srt.rd.rg.fm.bam --TMP_DIR /data/tmp > 102551_S18_L001.srt.rd.rg.FixMateInformation.log`

	Error Type           Count
	ERROR:MATE_NOT_FOUND 663303


### [DepthOfCoverage](https://software.broadinstitute.org/gatk/documentation/tooldocs/3.8-0/org_broadinstitute_gatk_tools_walkers_coverage_DepthOfCoverage.php)  
`docker run -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name gatk -it broadinstitute/gatk:latest gatk GenomeAnalysisTK -T DepthOfCoverage -I /data/102551_S18_L001.srt.rd.rg.fm.bam -R /data/GCA_000001405.15_GRCh38_full_analysis_set.fna -o /data/102551_S18_L001.srt.rd.rg.fm.DepthOfCoverage > 102551_S18_L001.srt.rd.rg.fm.DepthOfCoverage.log`

### [BuildBamIndex](https://software.broadinstitute.org/gatk/documentation/tooldocs/4.beta.6/picard_sam_BuildBamIndex.php)
`docker run -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name gatk -it broadinstitute/gatk:latest gatk BuildBamIndex -I /data/102551_S18_L001.final.bam -O /data/102551_S18_L001.final.bai -R /data/GCA_000001405.15_GRCh38_full_analysis_set.fna > 102551_S18_L001.final.BuildBamIndex.log`

***
### Перевыравнивание
[Local Realignment around Indels](https://software.broadinstitute.org/gatk/documentation/article.php?id=38)  


***

### [CollectAlignmentSummaryMetrics](https://software.broadinstitute.org/gatk/documentation/tooldocs/4.0.7.0/picard_analysis_CollectAlignmentSummaryMetrics.php)  
`
docker run -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name gatk -it broadinstitute/gatk:latest gatk CollectAlignmentSummaryMetrics -R /data/GCA_000001405.15_GRCh38_full_analysis_set.fna -I /data/102551_S18_L001.srt.rd.rg.bam -O /data/102551_S18_L001.srt.rd.rg.AlignmentSummaryMetrics.txt`

