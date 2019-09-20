A flexible read trimming tool for Illumina NGS data  

[Домашняя страница](http://www.usadellab.org/cms/?page=trimmomatic)  
[Контейнер](https://hub.docker.com/r/comics/trimmomatic/)  

`docker run -ti -v /media/sergey/Seagate\ Backup\ Plus\ Drive/bio/samples/102551_S18/:/data --name trimm quay.io/biocontainers/trimmomatic:0.39--1 java -jar /usr/local/share/trimmomatic-0.39-1/trimmomatic.jar PE /data/102551_S18_L001_R1_001.fastq.gz /data/102551_S18_L001_R2_001.fastq.gz /data/102551_S18_L001_R1_001.trm.fq.gz /data/102551_S18_L001_R1_001.trm.unpaired.fq.gz /data/102551_S18_L001_R2_001.trm.fq.gz /data/102551_S18_L001_R2_001.trm.unpaired.fq.gz ILLUMINACLIP:/data/adapters.fa:2:30:10:2:keepBothReads HEADCROP:7 CROP:139 MINLEN:35 -threads 7`

~~ILLUMINACLIP:/usr/local/share/trimmomatic-0.39-1/adapters/TruSeq3-SE.fa~~