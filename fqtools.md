## An efficient software suite for modern FASTQ file manipulation

[Исходные коды](https://github.com/alastair-droop/fqtools)  
[Контейнер](https://biocontainers.pro/#/tools/fqtools)

## Валидация FASTQ
`docker run -ti -v /media/sergey/Seagate\ Backup\ Plus\ Drive/bio/samples/102551_S18/:/data --name fqtools quay.io/biocontainers/fqtools:2.0--h099358a_3 fqtools -d validate /data/102551_S18_L001_R1_001.fastq.gz`
