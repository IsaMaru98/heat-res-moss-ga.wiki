
# Questions for grade 4 

## Reads quality control
1.​ What is the structure of a FASTQ file? How is the quality of the data stored in
the FASTQ files and how are paired reads identified?

A fastq format stores sequence data and it’s quality scores. The paired ends are identified by the suffixes R1 and R2 in the output files, corresponding to each read

- reds_R1.fastaq.gz
- reds_R2.fastaq.gz

Structure (per entry): 

- Sequence identifier
    - Information about the run and cluster
- The sequence
- A separator (+)
- Quality scores (Phread+33) reported with ACSII code , the conversion can be found [[here](https://help.basespace.illumina.com/files-used-by-basespace/quality-scores)](https://help.basespace.illumina.com/files-used-by-basespace/quality-scores)

2.​ What is read preprocessing?

Pre-processing is preparing the read for the assembly: 
- Removing adapters and low-quality bases
- Filtering out reads below quality thresholds
- Trimming poor quality ends

3.​ What parameters are of interest when looking into read quality?

- Presence of over-represented sequences: may indicate reading error or artifacts 
- N50: length of the shortest contig that covers 50% of the total length, is an indicator of the continuity of the contigs 
- Adapter contamination: the adapter must be removed during the pre-processing, 

## Genome and Metagenome Assembly
4.​ What does it mean to assemble genomic reads and what should the output
be?
The assembly is the process of aligning and merging reads into a coherent sequence
The output is the contiguous sequence that represents the genome 

5.​ What information can you get from the plots and reports given by the
assembler (if you get any)?

The assembler outputs two graph files assembly_graph.gfa and assembly_graph.gv, are useful to visualize the assembly as a grph where the nodes are the contigs and the edges are the overlaps between them. This could be a tool to understand the assembly complexity, but I did not dive into it. 

6.​ What intermediate steps generate informative output about the assembly?


7.​ How many contigs do you expect? How many do you obtain?


8.​ What are “contigs”, “unitigs” and “scaffolds”?
- Contigs: continuous sequences obtained with overlapping reads
- Unitig: is a read with no overlapping with conflicting sequences
- Scaffolds: are representations of sequences that are physically linked in the real 3-Dimensional space. 
9.​ Do you expect the same result between different assemblers, for the same
data?

- Not exactly the same, different assemblers follow different algorithms. 

10.​What does it mean that coverage of a genome is 98% at depth of 40X?

It means that 98% of the genome is covered by reads, with an average depth of 40 reads per base

11.​Would you expect to see other letters than A, T, G, C in the DNA sequence of
an assembly? If so, what would they mean?

There are some letters that could represent anomalies in the assembly, like 'N' which represents and unknown base, and other letters that represent ambiguity

![image](https://github.com/user-attachments/assets/65e8df41-2833-41e7-9001-69524cdc1dc2)
[source](https://se.promega.com/resources/guides/nucleic-acid-analysis/restriction-enzyme-resource/restriction-enzyme-resource-tables/iupac-ambiguity-codes-for-nucleotide-degeneracy/)

## Assembly evaluation
12.​What are the measures that we can use to summarize the quality of an
assembly? Name and explain at least three.

N50: Length of the shortest contig in the top 50% by total length.

Completeness: % of expected genes present (e.g., BUSCO).

Contiguity: Number of contigs (fewer = better).

13.​How does your assembly compare with the reference assembly? What could
have caused the differences?


14.​Do you think your assembly is better/worse than the public one?

## Annotation
18.​What is the difference between structural and functional annotation?

The structural annotation is the process of identifying and marking where the genes are in the genome. Location of exons, introns and another type of sequence. Whereas the functional annotation is the identification fo the biological roles of those genes. 

19.​What types of features are detected by the software? Would you trust the
prediction of some features over others and why?


20.​ Why is it more difficult to do the functional annotation in eukaryotic genomes?

Because eukaryotic genomes have introns and alternative splicing which makes more difficult to identify the function of the genes. 

21.​ How can you evaluate the quality of the obtained functional annotation?

By comparing the results with databases, make sure to look for 'Hypothetical proteins' and running BUSCO to assess the presence of core genes. 

## Homology search
22.​What available variants of Blast+ are out there and what type of
query/database do they use?

- blastn: Nucleotide query vs. nucleotide DB.
- blastp: Protein query vs. protein DB.
- blastx: Translated nucleotide vs. protein DB.

23.​How relevant is the output format that you choose?

Its very relevant because we need to know how are we going to read the output -outfmt 6 is machine readable and -outfmt 0 is human readable, but there are many options: 

```
*** Formatting options
 -outfmt <String>
   alignment view options:
     0 = pairwise,
     1 = query-anchored showing identities,
     2 = query-anchored no identities,
     3 = flat query-anchored, show identities,
     4 = flat query-anchored, no identities,
     5 = XML Blast output,
     6 = tabular,
     7 = tabular with comment lines,
     8 = Text ASN.1,
     9 = Binary ASN.1,
    10 = Comma-separated values,
    11 = BLAST archive format (ASN.1) 

   Options 6, 7, and 10 can be additionally configured to produce
   a custom format specified by space delimited format specifiers.
``` 
[Source](https://www.biostars.org/p/88944/#167021) 

## Mapping
25.​What are SAM files and what information can we find in them? How are BAM
files different from SAM files and why do we always want to have BAM
instead of SAM files?

- SAM: Alignment format, here we can find information of sequence alignments.   
- BAM: Binary SAM (smaller, faster).

- We want to have BAM files instead of SAM because SAM files are very heavy, and the BAM files carry the same information but in binary. 

26.​What percentage of your reads map back to your contigs? Why do you think
that is?
27.​What do you interpret from your read coverage differences across the
genome?
28.​Do you see big differences between replicates?

## Read counting
30.​ What is the distribution of the counts per gene (plot a histogram of read
counts per gene)? Are most genes expressed? How many counts would
indicate that a gene is expressed?

![image](https://github.com/user-attachments/assets/d48dd456-64c2-4d78-8300-cd43a5352b9e)


## Expression analyses
I could not perform the expression analysis, because I inputted the wrong file in the EggNOG sections, I'm re-running the process and the analysis will be discussed during the presentation

31.​If your expression results differ from those in the published article, why could
it be?
32.​How do the different samples and replicates cluster together?
33.​How did you sort your differential expression results? Why?
34.​Do you need a normalization step? What would you normalize against? Does
DESeq do it?

