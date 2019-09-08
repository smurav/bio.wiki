[Документация](http://bio-bwa.sourceforge.net/bwa.shtml)  
[Контейнер](https://hub.docker.com/r/biocontainers/bwa)  

Индексирование референсного генома  
`docker run -ti -v /home/sergey/storage/genome/bwa/:/data --name bwa biocontainers/bwa:v0.7.17-3-deb_cv1 bwa index GCA_000001405.15_GRCh38_full_analysis_set.fna
`