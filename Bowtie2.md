[Документация](http://bowtie-bio.sourceforge.net/bowtie2/manual.shtml#introduction)  
[Обучающее видео](https://www.coursera.org/learn/bioinformatika/lecture/enhzA/vyravnivaniie-s-pomoshch-iu-bowtie-bowtie-alignment)   
[Контейнер](https://hub.docker.com/r/biocontainers/bowtie2)  

`docker run -ti -v /.../bio/bt2/:/data --name bt2 biocontainers/bowtie2:v2.3.4.3-1-deb_cv1 bowtie2 -p 8 -x GCA_000001405.15_GRCh38_full_analysis_set.fna.bowtie_index -1 102551_S18_L001_R1_001.fastp.fq.gz -2 102551_S18_L001_R2_001.fastp.fq.gz -S 102551_S18_L001.sam
`