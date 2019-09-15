[Поиск вариантов](https://samtools.github.io/bcftools/howtos/variant-calling.html)

bcftools
### Поиск вариантов
`docker run -ti -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name variants biocontainers/samtools:v1.7.0_cv bcftools mpileup -f GCA_000001405.15_GRCh38_full_analysis_set.fna 102551_S18_L001.sorted.bam | bcftools call -mv -Ou -o 102551_S18_L001.calls.vcf
`