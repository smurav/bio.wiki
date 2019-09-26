[Домашняя страница](https://github.com/FRED-2/OptiType)  
[Контейнер](https://hub.docker.com/r/fred2/optitype)  
[Обработка данных](https://github.com/FRED-2/OptiType/issues/55)
[Human Genome Region MHC GRCh38.p13](https://www.ncbi.nlm.nih.gov/grc/human/regions/MHC?asm=GRCh38.p13)  
chr6:28,510,120-33,480,577  

### Индексирование BAM
`docker run -v /media/sergey/Seagate\ Backup\ Plus\ Drive/bio/samples/102551_S18_L001/:/data --name bai biocontainers/samtools:v1.7.0_cv4 samtools index -@ 4 102551_S18_L001.bt2.srt.rd.rg.rs.bam /data/102551_S18_L001.bt2.srt.rd.rg.rs.bai`  

### Filter out MHC region from WGS BAM file
`docker run -v /media/sergey/Seagate\ Backup\ Plus\ Drive/bio/samples/102551_S18_L001/:/data --name filter biocontainers/samtools:v1.7.0_cv4 samtools view -F 4 -b 102551_S18_L001.bt2.srt.rd.rg.rs.bam chr6:28510120-33480577 -o 102551_S18_L001.mhc.bam`  
  
~~`docker run -v /media/sergey/Seagate\ Backup\ Plus\ Drive/bio/samples/102551_S18_L001/:/data --name filter biocontainers/samtools:v1.7.0_cv4 samtools view -F 4 -b 102551_S18_L001.bt2.srt.rd.rg.rs.bam chr6:29940260-33086201 -o 102551_S18_L001.mhc.bam`~~

### Sort BAM file
`docker run -v /media/sergey/Seagate\ Backup\ Plus\ Drive/bio/samples/102551_S18_L001/:/data --name sort biocontainers/samtools:v1.7.0_cv4 samtools sort -n -l 1 /data/102551_S18_L001.mhc.bam -o /data/102551_S18_L001.mhc.srt.bam`  

### Check
`docker run -v /media/sergey/Seagate\ Backup\ Plus\ Drive/bio/samples/102551_S18_L001/:/data --name flagstat biocontainers/samtools:v1.7.0_cv4 samtools flagstat /data/102551_S18_L001.mhc.srt.bam -o /data/102551_S18_L001.mhc.srt.bam.flagstat`  

[Converting BAM to fastq](http://www.metagenomics.wiki/tools/samtools/converting-bam-to-fastq)  
`docker run -v /media/sergey/Seagate\ Backup\ Plus\ Drive/bio/samples/102551_S18_L001/:/data --name bam2fq biocontainers/samtools:v1.7.0_cv4 samtools bam2fq /data/102551_S18_L001.mhc.srt.bam -1 /data/102551_S18_L001.mhc.R1.fq -2 /data/102551_S18_L001.mhc.R2.fq`

`docker run -v /media/sergey/Seagate\ Backup\ Plus\ Drive/bio/samples/102551_S18_L001/:/data --name optitype -t fred2/optitype -i /data/102551_S18_L001.mhc.R1.fq /data/102551_S18_L001.mhc.R2.fq -d -o /data/`


***

### Extract pair reads as fastq files
`docker run -v /media/sergey/Seagate\ Backup\ Plus\ Drive/bio/samples/102551_S18_L001/:/data --name bed biocontainers/bedtools:v2.28.0_cv2 bedtools bamtofastq -i 102551_S18_L001.mhc.srt.bam -fq 102551_S18_L001.mhc.R1.fq -fq2 102551_S18_L001.mhc.R2.fq`

`samtools sort -n -l 1 subject1.mhc.bam subject1.mhc.sorted`
`bedtools bamtofastq -i subject1.mhc.sorted.bam -fq subject1.mhc-end1.fq -fq2 subject1.mhc-end2.fq`
`User razers3 for filtering out reads as suggested`
`razers3 --percent-identity 90 --max-hits 1 --distance-range 0`
`--output subject1.mhc-raz1.sam OptiType/data/hla_reference_dna.fasta subject1.mhc-end1.fq`
`razers3 --percent-identity 90 --max-hits 1 --distance-range 0`
`--output subject1.mhc-raz2.sam OptiType/data/hla_reference_dna.fasta subject1.mhc-end2.fq`
`Converting SAM files to fastq`
`cat subject1.mhc-raz1.sam grep -v ^@ | awk '{print "@""\n"0"\n+\n"1}' > subject1.mhc-raz1.fastq`
`cat subject1.mhc-raz2.sam grep -v ^@ | awk '{print "@""\n"0"\n+\n"1}' > subject1.mhc-raz2.fastq`
`Finally I'm trying to run the OptiType container on the two fastq files.`
`docker run -v /home/biodocker:/data/ -t fred2/optitype -i /home/biodocker/subject1.mhc-raz1.fastq /home/biodocker/subject1.mhc-raz2.fastq -d -o /home/biodocker`


`cat 102551_S18_L001.mhc.srt.fastq | grep '^@.*/1$' -A 3 --no-group-separator > 102551_S18_L001.mhc.R1.fq`
`cat 102551_S18_L001.mhc.srt.fastq | grep '^@.*/2$' -A 3 --no-group-separator > 102551_S18_L001.mhc.R2.fq`