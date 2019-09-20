[Домашняя страница](http://www.usadellab.org/cms/?page=trimmomatic)  
[Контейнер](https://hub.docker.com/r/comics/trimmomatic/)  

`java -jar trimmomatic-0.39.jar PE input_forward.fq.gz input_reverse.fq.gz output_forward_paired.fq.gz output_forward_unpaired.fq.gz output_reverse_paired.fq.gz output_reverse_unpaired.fq.gz ILLUMINACLIP:TruSeq3-PE.fa:2:30:10:2:keepBothReads LEADING:7 TRAILING:4 MINLEN:36`