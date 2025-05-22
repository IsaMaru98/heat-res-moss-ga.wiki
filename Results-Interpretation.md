# Assembly Quality
## FastQC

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

![image](https://github.com/user-attachments/assets/eeee8b84-db2a-4cf2-b77f-cbd76223c816)

</details> 

<details>
<summary>Polished</summary>

![image](https://github.com/user-attachments/assets/35f8f633-99e5-48da-8e06-615563ef6bf8)



</details> 

<details>

<summary>Scaffold</summary>

![image](https://github.com/user-attachments/assets/c4052e48-842d-4635-9218-1c96758e8f9d)

</details> 

### Spectra Assembly spectrum plots 
<details>
<summary>Assembly</summary>

![image](https://github.com/user-attachments/assets/e7210a36-6770-47b3-b857-4f3e776e6faa)

</details> 

<details>
<summary>Polished</summary>

![polished_eval polished_assembly spectra-cn st](https://github.com/user-attachments/assets/62521ba6-f0b8-480c-9cf2-147c34184f18)


</details> 

<details>

<summary>Scaffold</summary>

![image](https://github.com/user-attachments/assets/d3e81cb8-0d02-4657-b104-fd70b2481fcc)


</details> 

# Annotation 
# RNA Mapping 
# Differential Gene expression
### In the paper: 
## Gene Expression Patterns

37.44% of total genes showed differential expression under heat stress:

- 3,819 genes upregulated
- 6,253 genes downregulated
- 92 transcription factors upregulated
- 283 transcription factors downregulated


