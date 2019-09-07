[Документация](https://adapterremoval.readthedocs.io/en/latest/)  
[Контейнер](https://biocontainers.pro/#/tools/adapterremoval)  
[Исходные коды](https://github.com/MikkelSchubert/adapterremoval)  

`docker run -ti -v /home/sergey/storage/genome/adapters/:/data --tmpfs /home/sergey/storage/genome/adapters/tmp --name adapters quay.io/biocontainers/adapterremoval:2.3.1--hf3e9acd_0 AdapterRemoval --file1 /data/8214_S5_R1_001.fastq.gz --file2 /data/8214_S5_R2_001.fastq.gz --basename /data/8214_S5
 `