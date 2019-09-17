HISAT2 is a fast and sensitive alignment program for mapping next-generation sequencing reads (both DNA and RNA) to a population of human genomes (as well as to a single reference genome). 

[Домашняя страница](https://ccb.jhu.edu/software/hisat2/index.shtml)  
[Контейнер](https://hub.docker.com/r/greatfireball/hisat2)  

## Построение индекса
`docker run -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name ht2 -it greatfireball/hisat2 hisat2-build -p 7 -f /data/GCA_000001405.15_GRCh38_full_analysis_set.fna GCA_000001405.15_GRCh38_full_analysis_set > GCA_000001405.15_GRCh38_full_analysis_set.hisat2-build.log`

## Выравнивание
`docker run -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name ht2 -it greatfireball/hisat2 hisat2 -p 6 -x /data/GCA_000001405.15_GRCh38_full_analysis_set 
-1 102551_S18_L001_R1_001.fastp.fq.gz -2 102551_S18_L001_R2_001.fastp.fq.gz -S 102551_S18_L001.ht2.sam -t --summary-file 102551_S18_L001.ht2.summary --met-file 102551_S18_L001.ht2.metrics`

	Multiseed full-index search: 01:55:29
	119030759 reads; of these:
	  119030759 (100.00%) were paired; of these:
		8941115 (7.51%) aligned concordantly 0 times
		105619013 (88.73%) aligned concordantly exactly 1 time
		4470631 (3.76%) aligned concordantly >1 times
		----
		8941115 pairs aligned concordantly 0 times; of these:
		  363091 (4.06%) aligned discordantly 1 time
		----
		8578024 pairs aligned 0 times concordantly or discordantly; of these:
		  17156048 mates make up the pairs; of these:
			10810173 (63.01%) aligned 0 times
			5248471 (30.59%) aligned exactly 1 time
			1097404 (6.40%) aligned >1 times
	95.46% overall alignment rate
	Time searching: 01:55:36
	Overall time: 01:56:04
