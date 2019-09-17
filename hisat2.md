HISAT2 is a fast and sensitive alignment program for mapping next-generation sequencing reads (both DNA and RNA) to a population of human genomes (as well as to a single reference genome). 

[Домашняя страница](https://ccb.jhu.edu/software/hisat2/index.shtml)  
[Контейнер](https://hub.docker.com/r/greatfireball/hisat2)  

## Построение индекса
`docker run -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name ht2 -it greatfireball/hisat2 hisat2-build -p 7 -f /data/GCA_000001405.15_GRCh38_full_analysis_set.fna GCA_000001405.15_GRCh38_full_analysis_set > GCA_000001405.15_GRCh38_full_analysis_set.hisat2-build.log`