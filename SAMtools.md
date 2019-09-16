SAMtools — это набор утилит для обработки коротких фрагментов секвенированной ДНК в форматах SAM или BAM.  

[Описание](https://ru.wikipedia.org/wiki/SAMtools)  
[Официальный сайт](https://www.htslib.org/)  
[Исходные коды](https://github.com/samtools/samtools)  
[Контейнер](https://hub.docker.com/r/biocontainers/samtools/)


### Преобразование SAM в BAM
`docker run -ti -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name bam biocontainers/samtools:v1.7.0_cv4 samtools view -F 4 -b 102551_S18_L001.sam -o 102551_S18_L001.bam
`

### Сортировка BAM
`docker run -ti -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name sort biocontainers/samtools:v1.7.0_cv4 samtools sort -o 102551_S18_L001.sorted.bam 102551_S18_L001.bam
`

### Индексирование BAM
`docker run -ti -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name bai biocontainers/samtools:v1.7.0_cv4 samtools index 102551_S18_L001.sorted.bam /data/102551_S18_L001.bai
`
### Просмотр групп ридов
`docker run -ti -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name rg biocontainers/samtools:v1.7.0_cv4 /bin/bash -c "samtools view -H 102551_S18_L001.sorted.bam | grep  '@RG'"
`

### Статистика по флагам
`docker run -ti -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name flagstat biocontainers/samtools:v1.7.0_cv4 samtools flagstat 102551_S18_L001.sorted.bam > 02551_S18_L001.sorted.flagstat
`

### Статистика по индексу
`docker run -ti -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name idxstats biocontainers/samtools:v1.7.0_cv4 samtools idxstats 102551_S18_L001.bam > 02551_S18_L001.idxstats
`

### Удаление дупликаций
`docker run -ti -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name rmdup biocontainers/samtools:v1.7.0_cv4 samtools rmdup 102551_S18_L001.sorted.bam 102551_S18_L001.rmdup.bam
`

### Оценка глубины секвенирования
`docker run -ti -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name depth biocontainers/samtools:v1.7.0_cv4 samtools depth -Q 20 102551_S18_L001.rmdup.bam > 102551_S18_L001.depth
`   

[CollectAlignmentSummaryMetrics (Picard)](https://software.broadinstitute.org/gatk/documentation/tooldocs/4.0.7.0/picard_analysis_CollectAlignmentSummaryMetrics.php)  
`
docker run -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name gatk -it broadinstitute/gatk:latest java -jar picard.jar CollectAlignmentSummaryMetrics R=GCA_000001405.15_GRCh38_full_analysis_set.fna I=102551_S18_L001.rmdup.bam O=AlignmentSummaryMetrics.txt`