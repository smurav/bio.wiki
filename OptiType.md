[Домашняя страница](https://github.com/FRED-2/OptiType)  
[Контейнер](https://hub.docker.com/r/fred2/optitype)  
[Обработка данных](https://github.com/FRED-2/OptiType/issues/55)

`docker run -v /media/sergey/Seagate\ Expansion\ Drive/bio/samples/102551_S18/:/data --name optitype -t fred2/optitype -i /data/102551_S18_L001_R1_001.fp.fq.gz /data/102551_S18_L001_R2_001.fp.fq.gz -d -o /data/`