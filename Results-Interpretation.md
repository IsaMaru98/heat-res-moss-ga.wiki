# Assembly Quality
## FastQC

### Before trimming 

![image](https://github.com/user-attachments/assets/a17cc592-a704-4880-b80a-842ae6b1edb4)


![image](https://github.com/user-attachments/assets/e503a5ae-e82f-4b04-baa7-abc2506f9d03)

### After trimming 

![image](https://github.com/user-attachments/assets/c4acfdd6-9789-4032-8207-9d3bbab3fa87)

![image](https://github.com/user-attachments/assets/d583222f-2b86-41ec-befb-af04897c7d81)

Full results: [here](https://github.com/IsaMaru98/heat-res-moss-ga/tree/main/results/evaluation/fastqc)

The trimming process was carried on to familiar with Trimmomatic, not with the intention of improving the reads quality for assembly, because it was already good and the adapters had already been removed. 

![image](https://github.com/user-attachments/assets/e1d403c4-d936-47f6-9d2f-cd86273a4350)


## Quast
|  | Assembly | Polished | Scaffold | Original Paper |
| --- | --- | --- | --- | --- |
| Genome size (bp) | 16931749 | 17003009 | 17004209 | 191608406 |
| Longest scaffold (bp) |  |  | 15996546 | 24499556 |
| N50 scaffold (bp) |  |  | 15996546 | 14234889 |
| Longest contig (bp) | 4646258 | 4655404 |  | 15025146 |
| N50 of contig (bp) | 2069000 | 2073012 |  | 6604031 |
| GC ratio (%) | 42.09 | 41.93 | 41.93 | 41.36 |

With the Quast evaluation, we were able to obtain some essential metrics of quality, and compare them to the original paper. 
The genome size increases slightly with the Polishment and Scaffolding compared to the initial assembly. The GC % is conserved around 42% for all assemblies. The N50 values compared to the total length indicate a good contiguity of the genomes. 

The Quast plots show the **Cumulative Length** of the assembly, with the ordered contigs in the X-axis and the cumulative length in the Y-axis. A steep curve in the beginning is a good indication of the continuity of the contigs. This is the case for all of the assemblies, specially for the Scaffold one

<details>
<summary>Assembly</summary>

![image](C)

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

Done in the **polished assembly**, using the embryophyta datbase odb10

        ***** Results: *****

        C:9.4%[S:9.0%,D:0.4%],F:0.4%,M:90.2%,n:1614,E:3.3%         
        152     Complete BUSCOs (C)     (of which 5 contain internal stop codons)       
           
        146     Complete and single-copy BUSCOs (S)        
        6       Complete and duplicated BUSCOs (D)         
        7       Fragmented BUSCOs (F)                      
        1455    Missing BUSCOs (M)                         
        1614    Total BUSCO groups searched
Full results: [here](https://github.com/IsaMaru98/heat-res-moss-ga/tree/main/results/evaluation/busco)

The BUSCO search shows a completeness of only **9.4%**, this is a very low result that could be improved by adjusting some parameters in the assembly, is also important to consider that we only assembled one chromosome hence the low completeness. 

## Merqury

To understand the Merqury results, is important to clarify what is a k-mer in this context: A k-mer is just a short DNA sequence of length k. 

If a k-mer is found in reads but not in the assembly → Maybe the assembly missed something.

If a k-mer is found once in the assembly → Good! Likely a unique region.

If it appears many times in the assembly → Could be a repeat or an error.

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

With Merqury, we are able to evaluate the base completeness. Which in simple words means to verify if the nucleotides we expect from the readings are present in the assemblies. 
We obtained low % Error and high QV values, which indicates a good base accuracy. 

* QV = -10 Log10(error rate) -> according to this formula a low error rate (proportion of incorrect nucleotides) will be a high QV value
   * QV = 40 can be interpreted as a 99.99% of accuracy, this is an error rate of 1 / 1000 
It is important to note that the **QV increased** with the **polished** assembly. 

### Spectra Copy Number plots 

X-axis: k-mer multiplicity in the reads — how many times a k-mer appears in the sequencing reads.

Y-axis: Number of k-mers  with that multiplicity.

The black lines represent the k-mers only in the reads, this accumulation near the origin indicate sequencing errors.  
The read lines indicate that the k-mer appears only once in the assembly.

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

The visualization of the scaffold was performed with this online tool: [Juicebox](https://aidenlab.org/juicebox/)

![image](https://github.com/IsaMaru98/heat-res-moss-ga/blob/main/results/scaffold/image_2025-05-22_225622223.png)

In the image we can see a perfect diagonal, this indicates that there are not miss-assemblies in the scaffold. The hotspots in the diagonal can indicate repetitive sequence such as centromers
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

I made a mistake when running the EggNOG, I used the wrong input protein file, so the following results are not biologically relevant, although I will re-run and provide a biological interpretation for the final presentation. 

![bob-ross](https://github.com/user-attachments/assets/2b0d025f-680b-4df4-966b-6dc6d9968cfb)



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



|Highly downregulated     |   Downregulated  |    Low fold change    |      Upregulated |  Highly upregulated  |    Not significant |
|-------------------------|--------------------|------------------|--------------------|------------------------|-----------------|
|                 113       |           216     |             181        |          163      |            117        |         1461|


## In the paper: 
### Gene Expression Patterns

37.44% of total genes showed differential expression under heat stress:

- 3,819 genes upregulated
- 6,253 genes downregulated
- 92 transcription factors upregulated
- 283 transcription factors downregulated


