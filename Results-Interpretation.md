# Assembly Quality
## FastQC

### Before trimming 

![image](https://github.com/user-attachments/assets/a17cc592-a704-4880-b80a-842ae6b1edb4)


![image](https://github.com/user-attachments/assets/e503a5ae-e82f-4b04-baa7-abc2506f9d03)

### After trimming 

![image](https://github.com/user-attachments/assets/c4acfdd6-9789-4032-8207-9d3bbab3fa87)

![image](https://github.com/user-attachments/assets/d583222f-2b86-41ec-befb-af04897c7d81)

Full results: [here](https://github.com/IsaMaru98/heat-res-moss-ga/tree/main/results/evaluation/fastqc)

## Quast
|  | Assembly | Polished | Scaffold | Original Paper |
| --- | --- | --- | --- | --- |
| Genome size (bp) | 16931749 | 17003009 | 17004209 | 191608406 |
| Longest scaffold (bp) |  |  | 15996546 | 24499556 |
| N50 scaffold (bp) |  |  | 15996546 | 14234889 |
| Longest contig (bp) | 4646258 | 4655404 |  | 15025146 |
| N50 of contig (bp) | 2069000 | 2073012 |  | 6604031 |
| GC ratio (%) | 42.09 | 41.93 | 41.93 | 41.36 |

<details>
<summary>Assembly</summary>

![image](https://github.com/user-attachments/assets/e7210a36-6770-47b3-b857-4f3e776e6faa)

</details> 

<details>
<summary>Polished</summary>

![image](https://github.com/user-attachments/assets/f76edc47-f5b0-4c3e-b0aa-323a5609926b)


</details> 

<details>

<summary>Scaffold</summary>

![image](https://github.com/user-attachments/assets/d3e81cb8-0d02-4657-b104-fd70b2481fcc)


</details> 
Full results: [here](https://github.com/IsaMaru98/heat-res-moss-ga/tree/main/results/evaluation/quast)
## Busco

Done in the polished assembly, using the embryophyta datbase odb10

        ***** Results: *****

        C:9.4%[S:9.0%,D:0.4%],F:0.4%,M:90.2%,n:1614,E:3.3%         
        152     Complete BUSCOs (C)     (of which 5 contain internal stop codons)       
           
        146     Complete and single-copy BUSCOs (S)        
        6       Complete and duplicated BUSCOs (D)         
        7       Fragmented BUSCOs (F)                      
        1455    Missing BUSCOs (M)                         
        1614    Total BUSCO groups searched
Full results: [here](https://github.com/IsaMaru98/heat-res-moss-ga/tree/main/results/evaluation/busco)
## Merqury
### K-mer completeness 

| Assembly | Region | Found | Total | % Covered |
| --- | --- | --- | --- | --- |
| assembly | all | 468679074 | 468724666 | 99.99 |
| polished_assembly | all | 468701540 | 468724666 | 100.00 |
| scaffolds_scaffold | all | 468701540 | 468724666 | 100.00 |

### Quality Value (QV)

| Assembly	 | No support | Total | Error %  | QV |
| --- | --- | --- | --- | --- |
| assembly | 46896 | 16931077 | 0.0185 | 37.3 |
| polished_assembly | 24854 | 17002337 | 0.0098 | 40.1 |
| scaffolds_scaffold | 24854 | 17002295 | 0.0098 | 40.1 |

### Spectra Copy Number plots 
<details>
<summary>Assembly</summary>

![unpolished_eval assembly spectra-cn st](https://github.com/user-attachments/assets/cc508c60-7790-4840-a266-d096a8a376e8)


</details> 

<details>
<summary>Polished</summary>

![polished_eval polished_assembly spectra-cn st](https://github.com/user-attachments/assets/7e9f9bd1-24de-4b7f-8410-84b5a7515a39)



</details> 

<details>

<summary>Scaffold</summary>

![scaffold_eval scaffolds_scaffolds_final spectra-cn st](https://github.com/user-attachments/assets/c4d5af3e-a156-41d7-9c15-c07aed9e1408)


</details> 

### Spectra Assembly spectrum plots 
<details>
<summary>Assembly</summary>


![unpolished_eval spectra-asm st](https://github.com/user-attachments/assets/bc514f5f-c789-44f9-a4e6-2678573b9853)


</details> 

<details>
<summary>Polished</summary>

![polished_eval spectra-asm st](https://github.com/user-attachments/assets/ed94ef50-92ed-4e6e-bf87-566fb7c74cb8)

</details> 

<details>

<summary>Scaffold</summary>


![scaffold_eval spectra-asm st](https://github.com/user-attachments/assets/7619b27d-a1bf-4415-8290-39e6aaf659c4)



</details> 

Full results: [here](https://github.com/IsaMaru98/heat-res-moss-ga/tree/main/results/evaluation/merqury)

# Scaffold 

![image](https://github.com/IsaMaru98/heat-res-moss-ga/blob/main/results/scaffold/image_2025-05-22_225622223.png)

# Annotation 

By running Braker2 for the scaffolded masked genome several files where obtained, among them: 
* braker.gtf : contains predicted gene models and was used for FeatureCount 
```
 [isamaru@rackham3 braker]$ head braker.gtf 
scaffold_1	AUGUSTUS	stop_codon	10452516	10452518	.	-	0transcript_id "file_1_file_1_jg2226.t1"; gene_id "file_1_file_1_jg2226";
scaffold_1	AUGUSTUS	CDS	10452516	10453091	0.68	-	0	transcript_id "file_1_file_1_jg2226.t1"; gene_id "file_1_file_1_jg2226";
scaffold_1	AUGUSTUS	exon	10452516	10453091	.	-	.	transcript_id "file_1_file_1_jg2226.t1"; gene_id "file_1_file_1_jg2226";
scaffold_1	AUGUSTUS	intron	10453092	10453785	.	-	.	transcript_id "file_1_file_1_jg2226.t1"; gene_id "file_1_file_1_jg2226";

```
* braker.gff3: same infomation as braker.gtf but in .gff3 format 
```

[isamaru@rackham3 braker]$ head braker.gff3
scaffold_1	AUGUSTUS	mRNA	10452516	10454262	.	-	.	ID=file_1_file_1_jg2226.t1;Parent=file_1_file_1_jg2226;
scaffold_1	AUGUSTUS	stop_codon	10452516	10452518	.	-	0ID=file_1_file_1_jg2226.t1.stop1;Parent=file_1_file_1_jg2226.t1;
scaffold_1	AUGUSTUS	CDS	10452516	10453091	0.68	-	0	ID=file_1_file_1_jg2226.t1.CDS1;Parent=file_1_file_1_jg2226.t1;


```
* proteins.fa: predicted proteins in fasta format 

```

[isamaru@rackham3 braker]$ head proteins.fa 
>402070__402070
MSSQDLIDLAQAASGDCSIAAALGNISVGEARDSVAGTKAPGKKCGISTPPPAFADSRAG
QVIISKEQQQVAPMSASLKPTHVWSAVSRWLRWQGGDDNVAETSVVLDVEQEYQRAIRTD
SYVEFAERVAVARLNRETGTSAQGSVSPMPRSFERLAATLLEPEEDKILALLTTNKELGK
IPEIHQLVSEYLEESRKSSALWASLLKSIQSSRDRCQEIGGILKSQTSDQEILRELCSID
EGENLFSVAVVQQFQPLHDHCLGMQKKLDKIRKKVGKKLRLTRACLKVSTVILSIGCFIV
LLVTTLALFLAVAALVVGCKVFTFPIGYVVRRLNLRKRKKLNALERQWRQVEAVSQGTFV
VVQDLDTTRRLVMRLGSEIDFTNKAVAFSIRYREDRSMLSQSLERLRRNQMILSQLLDDL
EVNIYLSFMSINNTRREVCRQ*


```

![image](https://github.com/user-attachments/assets/3479d257-0606-4722-b2d8-c7a769a95f54)




# RNA Mapping 

The RNA reads were mapped to the **scaffold-ed masked** genome, and indexed bam file where obtained
```
[isamaru@rackham3 hisat2]$ ls 
control_1.sorted.bam	  control_2.sorted.bam.bai  heat_treated_1.sorted.bam	   heat_treated_2.sorted.bam.bai
control_1.sorted.bam.bai  control_3.sorted.bam	    heat_treated_1.sorted.bam.bai  heat_treated_3.sorted.bam
control_2.sorted.bam	  control_3.sorted.bam.bai  heat_treated_2.sorted.bam	   heat_treated_3.sorted.bam.bai


```

# Differential Gene expression
## My results 
* I performed a FeatureCount, this gives an output file called 'counts.txt'
* With AI assistance I created an [R code](https://github.com/IsaMaru98/heat-res-moss-ga/blob/main/code/diff_exp_analysis.R) that takes 'counts.txt' as input and performs functional annotation with DESeq2

Here are the results: 

**Volcano plot**

[Volcano_plot_labeled.pdf](https://github.com/user-attachments/files/20400192/Volcano_plot_labeled.pdf)

![image](https://github.com/user-attachments/assets/54213b6e-1247-4de7-8a78-e4411b5bbbba)

This plot presents the 30 most statistically significant deferentially expressed genes. 

**PCA plot**

[PCA_plot.pdf](https://github.com/user-attachments/files/20400345/PCA_plot.pdf)


![image](https://github.com/user-attachments/assets/75f8f660-a5f1-4a58-87ec-e0e18c93ee94)

**Deferentially expressed genes table**

[deseq2_results.csv](https://github.com/IsaMaru98/heat-res-moss-ga/blob/main/results/DGE/deseq2_results.csv)






## In the paper: 
### Gene Expression Patterns

37.44% of total genes showed differential expression under heat stress:

- 3,819 genes upregulated
- 6,253 genes downregulated
- 92 transcription factors upregulated
- 283 transcription factors downregulated


