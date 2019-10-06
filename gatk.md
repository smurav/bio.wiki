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


### [~~FixMateInformation~~](https://software.broadinstitute.org/gatk/documentation/tooldocs/4.0.8.1/picard_sam_FixMateInformation.php)
~~`docker run -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name gatk -it broadinstitute/gatk:latest gatk FixMateInformation -I /data/102551_S18_L001.srt.rd.rg.bam -O /data/102551_S18_L001.srt.rd.rg.fm.bam --TMP_DIR /data/tmp > 102551_S18_L001.srt.rd.rg.FixMateInformation.log`~~

	Error Type           Count
	ERROR:MATE_NOT_FOUND 663303

### [BuildBamIndex](https://software.broadinstitute.org/gatk/documentation/tooldocs/4.beta.6/picard_sam_BuildBamIndex.php)
`docker run -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name gatk -it broadinstitute/gatk:latest gatk BuildBamIndex -I /data/102551_S18_L001.final.bam -O /data/102551_S18_L001.final.bai -R /data/GCA_000001405.15_GRCh38_full_analysis_set.fna > 102551_S18_L001.final.BuildBamIndex.log`

***
### Перевыравнивание
[Local Realignment around Indels](https://software.broadinstitute.org/gatk/documentation/article.php?id=38)  


***

### [CollectAlignmentSummaryMetrics](https://software.broadinstitute.org/gatk/documentation/tooldocs/4.0.7.0/picard_analysis_CollectAlignmentSummaryMetrics.php)  
`
docker run -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name gatk -it broadinstitute/gatk:latest gatk CollectAlignmentSummaryMetrics -R /data/GCA_000001405.15_GRCh38_full_analysis_set.fna -I /data/102551_S18_L001.srt.rd.rg.bam -O /data/102551_S18_L001.srt.rd.rg.AlignmentSummaryMetrics.txt`

### [CollectWgsMetrics](https://software.broadinstitute.org/gatk/documentation/tooldocs/4.0.0.0/picard_analysis_CollectWgsMetrics.php)
`
docker run -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name gatk -it broadinstitute/gatk:latest gatk CollectWgsMetrics -R /data/GCA_000001405.15_GRCh38_full_analysis_set.fna -I /data/102551_S18_L001.srt.rd.rg.rs.bam -O /data/102551_S18_L001.srt.rd.rg.rs.WgsMetrics.txt`

|Метрика|Значение|Описание|
|:---|:---:|:---|
|GENOME_TERRITORY|3035564573|The number of non-N bases in the genome reference over which coverage will be evaluated.|
|MEAN_COVERAGE|8.788344|The mean coverage in bases of the genome territory, after all filters are applied.|
|SD_COVERAGE|4.468303|The standard deviation of coverage of the genome after all filters are applied.|
|MEDIAN_COVERAGE|9|The median coverage in bases of the genome territory, after all filters are applied.|
|MAD_COVERAGE|3|The median absolute deviation of coverage of the genome after all filters are applied.|
|PCT_EXC_ADAPTER|0||
|PCT_EXC_MAPQ|0.10257|The fraction of aligned bases that were filtered out because they were in reads with low mapping quality (default is < 20).|
|PCT_EXC_DUPE|0|The fraction of aligned bases that were filtered out because they were in reads marked as duplicates.|
|PCT_EXC_UNPAIRED|0|The fraction of aligned bases that were filtered out because they were in reads without a mapped mate pair.|
|PCT_EXC_BASEQ|0.025339|The fraction of aligned bases that were filtered out because they were of low base quality (default is < 20).|
|PCT_EXC_OVERLAP|0.012143|The fraction of aligned bases that were filtered out because they were the second observation from an insert with overlapping reads.|
|PCT_EXC_CAPPED|0.000627|The fraction of aligned bases that were filtered out because they would have raised coverage above the capped value (default cap = 250x).|
|PCT_EXC_TOTAL|0.140678|The total fraction of aligned bases excluded due to all filters.|
|PCT_1X|0.904929|The fraction of bases that attained at least 1X sequence coverage in post-filtering bases.|
|PCT_5X|0.850055|The fraction of bases that attained at least 5X sequence coverage in post-filtering bases.|
|PCT_10X|0.46103|The fraction of bases that attained at least 10X sequence coverage in post-filtering bases.|
|PCT_15X|0.078988|The fraction of bases that attained at least 15X sequence coverage in post-filtering bases.|
|PCT_20X|0.004674|The fraction of bases that attained at least 20X sequence coverage in post-filtering bases.|
|PCT_25X|0.000362|The fraction of bases that attained at least 25X sequence coverage in post-filtering bases.|
|PCT_30X|0.000171|The fraction of bases that attained at least 30X sequence coverage in post-filtering bases.|
|PCT_40X|0.000077|The fraction of bases that attained at least 40X sequence coverage in post-filtering bases.|
|PCT_50X|0.000042|The fraction of bases that attained at least 50X sequence coverage in post-filtering bases.|
|PCT_60X|0.000028|The fraction of bases that attained at least 60X sequence coverage in post-filtering bases.|
|PCT_70X|0.000023|The fraction of bases that attained at least 70X sequence coverage in post-filtering bases.|
|PCT_80X|0.00002|The fraction of bases that attained at least 80X sequence coverage in post-filtering bases.|
|PCT_90X|0.000018|The fraction of bases that attained at least 90X sequence coverage in post-filtering bases.|
|PCT_100X|0.000016|The fraction of bases that attained at least 100X sequence coverage in post-filtering bases.|
|HET_SNP_SENSITIVITY|0.857469|The theoretical HET SNP sensitivity.|
|HET_SNP_Q|8|The Phred Scaled Q Score of the theoretical HET SNP sensitivity.|

***
## Аннотирование

### [Подготовка индекса](https://gatkforums.broadinstitute.org/gatk/discussion/1601/how-can-i-prepare-a-fasta-file-to-use-as-reference)
`docker run -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name dict -it broadinstitute/gatk:latest gatk CreateSequenceDictionary -R /data/GCA_000001405.15_GRCh38_full_analysis_set.fna -O /data/GCA_000001405.15_GRCh38_full_analysis_set.dict`

### [IndexFeatureFile](https://software.broadinstitute.org/gatk/documentation/tooldocs/4.0.3.0/org_broadinstitute_hellbender_tools_IndexFeatureFile.php)
`docker run -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name tbi -it broadinstitute/gatk:latest gatk IndexFeatureFile -F /data/102551_S18_L001.ht2.srt.rd.rg.vcf.gz -O /data/102551_S18_L001.ht2.srt.rd.rg.vcf.gz.tbi`

### [VariantAnnotator](https://software.broadinstitute.org/gatk/documentation/tooldocs/3.8-0/org_broadinstitute_gatk_tools_walkers_annotator_VariantAnnotator.php)  
`docker run -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name ann -it broadinstitute/gatk:latest gatk VariantAnnotator -I /data/102551_S18_L001.ht2.srt.rd.rg.bam -V /data/102551_S18_L001.ht2.srt.rd.rg.vcf.gz -R /data/GCA_000001405.15_GRCh38_full_analysis_set.fna -O /data/102551_S18_L001.ht2.srt.rd.rg.ann.vcf -A Coverage --dbsnp /data/clinvar_20190909.vcf.gz
`  
[VariantAnnotator and multiple records in resources](https://gatkforums.broadinstitute.org/gatk/discussion/5125/variantannotator-and-multiple-records-in-resources)  


### [Анализ аннотаций](https://samtools.github.io/bcftools/howtos/plugin.split-vep.html)  
`docker run -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name vep biocontainers/bcftools:v1.9-1-deb_cv1 bcftools +split-vep /data/102551_S18_L001.ht2.srt.rd.rg.ann.vcf -A tab -Ov -o /data/102551_S18_L001.ht2.srt.rd.rg.ann.vep`

## [Выборка вариантов](https://software.broadinstitute.org/gatk/documentation/article.php?id=1255)  
[Методика](http://wiki.bioinformaticsinstitute.ru/wiki/%D0%9E%D0%BF%D1%80%D0%B5%D0%B4%D0%B5%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5_%D0%B2%D0%B0%D1%80%D0%B8%D0%B0%D0%BD%D1%82%D0%BE%D0%B2_(variant_calling)#.D0.9E.D0.BF.D1.80.D0.B5.D0.B4.D0.B5.D0.BB.D0.B5.D0.BD.D0.B8.D0.B5_.D0.B2.D0.B0.D1.80.D0.B8.D0.B0.D0.BD.D1.82.D0.BE.D0.B2_.D0.B2_GATK:_.D0.BE.D0.B1.D1.89.D0.B8.D0.B5_.D1.81.D0.BE.D0.BE.D0.B1.D1.80.D0.B0.D0.B6.D0.B5.D0.BD.D0.B8.D1.8F)  
[SelectVariants](https://software.broadinstitute.org/gatk/documentation/tooldocs/3.8-0/org_broadinstitute_gatk_tools_walkers_variantutils_SelectVariants.php)    

### [Наличие упоминаний в БД](https://gatkforums.broadinstitute.org/gatk/discussion/1601/how-can-i-prepare-a-fasta-file-to-use-as-reference)
`docker run -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name select broadinstitute/gatk:latest gatk SelectVariants -R /data/GCA_000001405.15_GRCh38_full_analysis_set.fna -V 102551_S18_L001.ht2.srt.rd.rg.ann.vcf -select 'DB' -o 102551_S18_L001.ht2.srt.rd.rg.ann.db.vcf`

### [VariantsToTable](https://software.broadinstitute.org/gatk/documentation/tooldocs/3.8-0/org_broadinstitute_gatk_tools_walkers_variantutils_VariantsToTable.php)
`docker run -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name table broadinstitute/gatk:latest gatk VariantsToTable -R /data/GCA_000001405.15_GRCh38_full_analysis_set.fna -V /data/102551_S18_L001.ht2.srt.rd.rg.ann.vcf -F CHROM -F POS -F ID -F QUAL -F AC -GF PL -F AD -O /data/102551_S18_L001.ht2.srt.rd.rg.ann.table
`

### [LiftoverVcf](https://software.broadinstitute.org/gatk/documentation/tooldocs/current/picard_vcf_LiftoverVcf.php)
[LiftoverVCF chain file for b37 to hg38](https://gatkforums.broadinstitute.org/gatk/discussion/12523/liftovervcf-chain-file-for-b37-to-hg38)
