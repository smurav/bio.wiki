A flexible read trimming tool for Illumina NGS data  

[Домашняя страница](http://www.usadellab.org/cms/?page=trimmomatic)  
[Контейнер](https://hub.docker.com/r/comics/trimmomatic/)  

`docker run -ti -v /media/sergey/Seagate\ Backup\ Drive/bio/samples/102551_S18/:/data --name trimm quay.io/biocontainers/trimmomatic:0.39--1 java -jar trimmomatic-0.39.jar PE 102551_S18_L001_R1_001.fastq.gz 102551_S18_L001_R2_001.fastq.gz 102551_S18_L001_R1_001.trm.fq.gz 102551_S18_L001_R1_001.trm.unpaired.fq.gz 102551_S18_L001_R2_001.trm.fq.gz 102551_S18_L001_R2_001.trm.unpaired.fq.gz ILLUMINACLIP:TruSeq3-PE.fa:2:30:10:2:keepBothReads LEADING:7 TRAILING:4 MINLEN:36`