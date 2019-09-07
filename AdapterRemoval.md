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

***
`AdapterRemoval ver. 2.3.0
Trimming of single-end reads


[Adapter sequences]
Adapter1[1]: AGATCGGAAGAGCACACGTCTGAACTCCAGTCACNNNNNNATCTCGTATGCCGTCTTCTGCTTG
Adapter2[1]: AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGTAGATCTCGGTGGTCGCCGTATCATT


[Adapter trimming]
RNG seed: 3503842725
Alignment shift value: 2
Global mismatch threshold: 0.333333
Quality format (input): Phred+33
Quality score max (input): 41
Quality format (output): Phred+33
Quality score max (output): 41
Mate-number separator (input): '/'
Trimming 5p: 0
Trimming 3p: 0
Trimming Ns: No
Trimming Phred scores <= 2: No
Trimming using sliding windows: No
Minimum genomic length: 15
Maximum genomic length: 4294967295
Collapse overlapping reads: No
Minimum overlap (in case of collapse): 11
Minimum adapter overlap: 0


[Trimming statistics]
Total number of reads: 640521027
Number of unaligned reads: 597933201
Number of well aligned reads: 42587826
Number of discarded mate 1 reads: 325
Number of singleton mate 1 reads: 640520702
Number of reads with adapters[1]: 42587826
Number of retained reads: 640520702
Number of retained nucleotides: 96229210428
Average length of retained reads: 150.236


[Length distribution]
Length	Mate1	Discarded	All
0	0	13	13
1	0	2	2
2	0	3	3
3	0	20	20
4	0	20	20
5	0	31	31
6	0	22	22
7	0	15	15
8	0	50	50
9	0	10	10
10	0	33	33
11	0	21	21
12	0	21	21
13	0	34	34
14	0	30	30
15	57	0	57
16	47	0	47
17	27	0	27
18	71	0	71
19	51	0	51
20	74	0	74
21	126	0	126
22	167	0	167
23	153	0	153
24	179	0	179
25	184	0	184
26	205	0	205
27	179	0	179
28	234	0	234
29	243	0	243
30	263	0	263
31	263	0	263
32	293	0	293
33	259	0	259
34	295	0	295
35	19763	0	19763
36	2092	0	2092
37	2005	0	2005
38	2104	0	2104
39	2206	0	2206
40	2368	0	2368
41	2441	0	2441
42	2434	0	2434
43	2530	0	2530
44	2699	0	2699
45	2715	0	2715
46	2672	0	2672
47	2738	0	2738
48	2792	0	2792
49	2989	0	2989
50	2951	0	2951
51	3072	0	3072
52	3008	0	3008
53	3057	0	3057
54	3287	0	3287
55	3372	0	3372
56	3414	0	3414
57	3433	0	3433
58	3462	0	3462
59	3647	0	3647
60	3675	0	3675
61	3751	0	3751
62	3890	0	3890
63	3729	0	3729
64	3932	0	3932
65	4065	0	4065
66	4168	0	4168
67	4066	0	4066
68	4131	0	4131
69	4160	0	4160
70	4353	0	4353
71	4381	0	4381
72	4450	0	4450
73	4522	0	4522
74	4573	0	4573
75	4684	0	4684
76	4758	0	4758
77	4768	0	4768
78	4950	0	4950
79	4922	0	4922
80	4975	0	4975
81	5194	0	5194
82	5239	0	5239
83	5220	0	5220
84	5368	0	5368
85	5592	0	5592
86	5492	0	5492
87	5626	0	5626
88	5638	0	5638
89	5882	0	5882
90	6114	0	6114
91	5971	0	5971
92	6025	0	6025
93	6256	0	6256
94	6570	0	6570
95	6598	0	6598
96	6688	0	6688
97	6880	0	6880
98	7024	0	7024
99	7299	0	7299
100	7425	0	7425
101	7568	0	7568
102	7787	0	7787
103	8060	0	8060
104	8353	0	8353
105	8688	0	8688
106	8978	0	8978
107	9228	0	9228
108	9781	0	9781
109	9954	0	9954
110	10483	0	10483
111	11049	0	11049
112	11303	0	11303
113	11801	0	11801
114	12014	0	12014
115	12855	0	12855
116	13360	0	13360
117	13863	0	13863
118	14647	0	14647
119	15254	0	15254
120	16069	0	16069
121	16881	0	16881
122	16632	0	16632
123	19020	0	19020
124	20906	0	20906
125	21813	0	21813
126	26196	0	26196
127	24695	0	24695
128	27377	0	27377
129	41952	0	41952
130	58382	0	58382
131	66009	0	66009
132	105169	0	105169
133	158547	0	158547
134	194160	0	194160
135	269848	0	269848
136	596187	0	596187
137	494764	0	494764
138	868543	0	868543
139	961524	0	961524
140	412110	0	412110
141	586744	0	586744
142	182868	0	182868
143	321920	0	321920
144	876207	0	876207
145	1942938	0	1942938
146	3213384	0	3213384
147	10051433	0	10051433
148	15311790	0	15311790
149	56404714	0	56404714
150	149914041	0	149914041
151	396789228	0	396789228`