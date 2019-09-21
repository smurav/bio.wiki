[Документация](http://bio-bwa.sourceforge.net/bwa.shtml)  
[Контейнер](https://hub.docker.com/r/biocontainers/bwa)  

### Индексирование референсного генома  
`docker run -ti -v /home/sergey/storage/genome/bwa/:/data --name bwa biocontainers/bwa:v0.7.17-3-deb_cv1 bwa index GCA_000001405.15_GRCh38_full_analysis_set.fna
`

 
### Выравнивание генома  
`docker run --log-driver json-file --log-opt max-size=10m -v /media/sergey/Seagate\ Backup\ Plus\ Drive/bio/samples/102551_S18/:/data --name bwa biocontainers/bwa:v0.7.17-3-deb_cv1 bwa bwasw -t 6 GCA_000001405.15_GRCh38_full_analysis_set.fna 102551_S18_L001_R1_001.fastp.fq.gz 102551_S18_L001_R2_001.fastp.fq.gz -f 102551_S18_L001.fp.bwa.sam > 102551_S18_L001.fp.bwa.sam.log
`