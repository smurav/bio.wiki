[Документация](https://adapterremoval.readthedocs.io/en/latest/)  
[Контейнер](https://biocontainers.pro/#/tools/adapterremoval)  
[Исходные коды](https://github.com/MikkelSchubert/adapterremoval)  

`docker run -ti -v /home/sergey/storage/genome/adapters/:/data --name adapters quay.io/biocontainers/adapterremoval:2.3.1--hf3e9acd_0 AdapterRemoval --file1 /data/8214_S5_R1_001.fastq.gz --file2 /data/8214_S5_R2_001.fastq.gz --basename /data/8214_S5
 `  
`Trimming paired end reads ...
Opening FASTQ file '/data/8214_S5_R1_001.fastq.gz', line numbers start at 1
Opening FASTQ file '/data/8214_S5_R2_001.fastq.gz', line numbers start at 1
Processed 853,254,144 reads in 3:42:56.8s; 67,000 reads per second ...
Error reading FASTQ record at line 1706726045; aborting:
    invalid FASTQ record; sequence/quality length does not match
Aborting thread due to error.
ERROR: AdapterRemoval did not run to completion;
       do NOT make use of resulting trimmed reads!
`  

***

`docker run -ti -v /home/sergey/storage/genome/adapters/:/data -v /home/sergey/storage/genome/adapters/run:/run --name adapters quay.io/biocontainers/adapterremoval:2.3.1--hf3e9acd_0 AdapterRemoval --file1 /data/8214_S5_R2_001.fastq.gz --basename /data/8214_S5_R2_2
Trimming single ended reads ...
Opening FASTQ file '/data/8214_S5_R2_001.fastq.gz', line numbers start at 1
Processed a total of 640,521,027 reads in 2:11:45.5s; 81,000 reads per second on average ...
`