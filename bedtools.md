## A powerful toolset for genome arithmetic  

[Контейнер](https://hub.docker.com/r/biocontainers/bedtools/)  
[Домашняя страница](https://bedtools.readthedocs.io/en/latest/index.html)

### Получение интервалов
`docker run -ti -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name bed biocontainers/bedtools:v2.28.0_cv2 bedtools bamtobed -i 102551_S18_L001.sorted.bam > 102551_S18_L001.sorted.bed
`