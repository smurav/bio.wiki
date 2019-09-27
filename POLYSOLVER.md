Enables high precision Human Leukocyte Antigen (HLA)-typing even. POLYSOLVER uses relatively low coverage whole exome sequencing (WES) data and a subsequent mutation detection pipeline that is based on the inferred alleles to detect mutations in HLA genes. The tool is able to infer HLA-type information with 97 per cent sensitivity and 98 per cent precision from exome-capture sequencing data. It can extract sequence and mutation information from other polymorphic regions in the genome.  

[Домашняя страница](https://omictools.com/polysolver-tool)  
[Исходные коды](https://github.com/jason-weirather/hla-polysolver)  
[Работа с контейнером](https://software.broadinstitute.org/cancer/cga/polysolver_run)  
[Контейнер](https://hub.docker.com/r/sachet/polysolver)  

### Индексирование BAM
`docker run -v /media/sergey/Seagate\ Backup\ Plus\ Drive/bio/samples/102551_S18_L001/:/data --name bai biocontainers/samtools:v1.7.0_cv4 samtools index -@ 4 /home/docker/102551_S18_L001.mhc.bam /data/1/home/docker/102551_S18_L001.mhc.bai`


`docker run --name polysolver -v /media/sergey/Seagate\ Backup\ Plus\ Drive/bio/samples/102551_S18_L001/:/home/docker sachet/polysolver:v4 bash /home/polysolver/scripts/shell_call_hla_type /home/docker/102551_S18_L001.mhc.bam Unknown 1 hg19 STDFQ 0 /home/docker`