## A powerful toolset for genome arithmetic  

[Контейнер](https://hub.docker.com/r/biocontainers/bedtools/)  
[Домашняя страница](https://bedtools.readthedocs.io/en/latest/index.html)

### Оценка глубины и ширины секвенирования
`docker run -ti -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name depth biocontainers/bedtools:v2.28.0_cv2 samtools depth 102551_S18_L001.rmdup.bam > 102551_S18_L001.depth
`