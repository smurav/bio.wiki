[Документация](https://adapterremoval.readthedocs.io/en/latest/)  
[Контейнер](https://biocontainers.pro/#/tools/adapterremoval)  
[Исходные коды](https://github.com/MikkelSchubert/adapterremoval)  

### Идентификация адаптеров
`docker run -ti -v /home/sergey/storage/bio/adapters/:/data --name adapters quay.io/biocontainers/adapterremoval:2.3.1--hf3e9acd_0 AdapterRemoval --identify-adapters --file1 /data/8214_S5_R1_001.fastq.gz --file2 /data/8214_S5_R2_001.fastq.gz
`

### Удаление адаптеров
`docker run -ti -v /home/sergey/storage/bio/adapters/:/data --name adapters quay.io/biocontainers/adapterremoval:2.3.1--hf3e9acd_0 AdapterRemoval --file1 /data/8214_S5_R1_001.fastq.gz --file2 /data/8214_S5_R2_001.fastq.gz --basename /data/8214_S5 --trimns --trimqualities --collapse --gzip --threads 8 --adapter1 AGATCGGAAGAGCACACGTCTGAACTCCAGTCA --adapter2 AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT
`  
`
Trimming paired end reads ...
Opening FASTQ file '/data/8214_S5_R1_001.fastq.gz', line numbers start at 1
Opening FASTQ file '/data/8214_S5_R2_001.fastq.gz', line numbers start at 1
Processed a total of 1,281,042,054 reads in 6:56:28.6s; 51,000 reads per second on average ...
`  

### Удаление адаптеров и индексов
`docker run -ti -v /media/sergey/Seagate\ Expansion\ Drive/bio/adapters/:/data --name adapters quay.io/biocontainers/adapterremoval:2.3.1--hf3e9acd_0 AdapterRemoval --file1 /data/8214_S5_R1_001.fastq.gz --file2 /data/8214_S5_R2_001.fastq.gz --basename /data/8214 --trimns --trimqualities --collapse --gzip --threads 8 --adapter1 AGATCGGAAGAGCACACGTCTGAACTCCAGTCA --adapter2 AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT --barcode-list /data/8214_barcodes.txt
`  