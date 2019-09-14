SAMtools — это набор утилит для обработки коротких фрагментов секвенированной ДНК в форматах SAM или BAM.  

[Описание](https://ru.wikipedia.org/wiki/SAMtools)  
[Официальный сайт](https://www.htslib.org/)  
[Исходные коды](https://github.com/samtools/samtools)  
[Контейнер](https://hub.docker.com/r/biocontainers/samtools/)


### Преобразование SAM в BAM
`docker run -ti --log-driver json-file --log-opt max-size=10m -v /media/sergey/Seagate\ Expansion\ Drive/bio/bt2/:/data --name sam biocontainers/samtools:v1.7.0_cv4 samtools view -F 4 -b 102551_S18_L001.sam -o 102551_S18_L001.bam
`
### Сортировка BAM
`docker run -ti -v /media/sergey/Seagate\ Expansion\ Drive/bio/bt2/:/data --name sort biocontainers/samtools:v1.7.0_cv4 samtools view -F 4 -b 102551_S18_L001.sam -o samtools sort -T /data/102551_S18_L001.sorted -o 102551_S18_L001.sorted.bam 102551_S18_L001.bam
`
