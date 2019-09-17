[Документация](http://bowtie-bio.sourceforge.net/bowtie2/manual.shtml#introduction)  
[Обучающее видео](https://www.coursera.org/learn/bioinformatika/lecture/enhzA/vyravnivaniie-s-pomoshch-iu-bowtie-bowtie-alignment)   
[Контейнер](https://hub.docker.com/r/biocontainers/bowtie2)  

## Выравнивание

`docker run -ti -v /.../bio/bt2/:/data --name bt2 biocontainers/bowtie2:v2.3.1_cv1 bowtie2 -p 8 -x GCA_000001405.15_GRCh38_full_analysis_set.fna.bowtie_index -1 102551_S18_L001_R1_001.fastp.fq.gz -2 102551_S18_L001_R2_001.fastp.fq.gz -S 102551_S18_L001.sam
`  

	119030759 reads; of these:
	  119030759 (100.00%) were paired; of these:
		11016266 (9.25%) aligned concordantly 0 times
		92094490 (77.37%) aligned concordantly exactly 1 time
		15920003 (13.37%) aligned concordantly >1 times
		----
		11016266 pairs aligned concordantly 0 times; of these:
		  7256867 (65.87%) aligned discordantly 1 time
		----
		3759399 pairs aligned 0 times concordantly or discordantly; of these:
		  7518798 mates make up the pairs; of these:
			2527412 (33.61%) aligned 0 times
			1507002 (20.04%) aligned exactly 1 time
			3484384 (46.34%) aligned >1 times
	98.94% overall alignment rate