[Исходные коды](https://github.com/samtools/bcftools)  
[Контейнер](https://hub.docker.com/r/biocontainers/bcftools)  
[Методика поиска вариантов](https://samtools.github.io/bcftools/howtos/variant-calling.html)  

### Поиск вариантов
`docker run -ti -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name variants biocontainers/bcftools:v1.9-1-deb_cv1 /bin/bash -c "bcftools mpileup -f GCA_000001405.15_GRCh38_full_analysis_set.fna 102551_S18_L001.sorted.bam | bcftools call -mv -Oz --threads 7 -o 102551_S18_L001.vcf"
`
### Статистика
`docker run -ti -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name stats biocontainers/bcftools:v1.9-1-deb_cv1 bcftools stats 102551_S18_L001.vcf
`

### [Транзиции и трансверсии](https://ru.wikipedia.org/wiki/%D0%A2%D1%80%D0%B0%D0%BD%D0%B7%D0%B8%D1%86%D0%B8%D1%8F)

`docker run -ti -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name vcf_filter biocontainers/bcftools:v1.9-1-deb_cv1 /bin/bash -c "bcftools filter -i'%QUAL>20' 102551_S18_L001.vcf | bcftools stats | grep TSTV"
`  

    # TSTV, transitions/transversions:
    # TSTV  [2]id   [3]ts   [4]tv   [5]ts/tv    [6]ts (1st ALT) [7]tv (1st ALT) [8]ts/tv (1st ALT)
    TSTV    0       2124971 1024611 2.07        2124680         1024081         2.07

### [Useful metrics](https://samtools.github.io/bcftools/howtos/variant-calling.html)

* sequencing depth (DP bigger than twice the average depth indicates problematic regions and is often enriched for artefacts)
* the minimum number of high-quality non-reference reads
* proximity to indels (bcftools filter -g)

`docker run -ti -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name vcf biocontainers/bcftools:v1.9-1-deb_cv1 /bin/bash -c "bcftools filter -sLowQual -g3 -G10 
    -e'%QUAL<10 || (RPB<0.1 && %QUAL<15) || (AC<2 && %QUAL<15) || %MAX(DV)<=3 || %MAX(DV)/%MAX(DP)<=0.3' 
    102551_S18_L001.vcf"
`  
