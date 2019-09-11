Оценка качества исходных данных  

[Официальный сайт](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/)  
[Исходный коды](https://github.com/s-andrews/FastQC)  
[Документация](https://dnacore.missouri.edu/PDF/FastQC_Manual.pdf)  
[Видео №1](https://www.youtube.com/watch?v=bz93ReOv87Y) 
[Видео №2](https://www.coursera.org/learn/bioinformatika/lecture/saTiH/provierka-kachiestva-fastqc-quality-check-fastqc)  
[Контейнер](https://hub.docker.com/r/biocontainers/fastqc)  

`docker run -ti -v /home/sergey/storage/bio/fastqc/:/data --name fastqc biocontainers/fastqc:v0.11.5_cv4 fastqc 8214_S5_R1_001.fastq.gz 8214_S5_R2_001.fastq.gz -t 8 -o /data/out -d /data/tmp`
