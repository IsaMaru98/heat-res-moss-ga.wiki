# Overview 

* **How to run the scripts?** 
   * The snippets bellow show only the core code of each process. Every single snippet must be contained in a bash script to send it to the computation nodes. The script was the following structure: 

```bash
#!/bin/bash -l
#SBATCH -A uppmax2025-3-3
#SBATCH -M snowy
#SBATCH -p core
#SBATCH -n 2
#SBATCH -t 00:00:00
#SBATCH -J job_name
#SBATCH --mail-type=ALL
#SBATCH --mail-user your_email
#SBATCH --output=%x.%j.out
# Load modules
module load bioinfo-tools
module load ....
# Your commands
<Command_1...>
<Command_2...>


```
once you have your full script send it to Uppmax:` sbatch my_job.sh` 
* Tips 
   * Before running Braker2 in sbatch mode:
      * load the modules: `module load bioinfo-tools braker/2.1.6`   
      * Create a copy of Augustus config in the working directory `cd $JOB_DIR` `source $AUGUSTUS_CONFIG_COPY` (You must load braker before using the source command) 
      * Change permission to the species subfolder: `chmod a+w -R augustus_config/species`
      * Copy the GeneMark license key: `cp -vf /sw/bioinfo/GeneMark/4.33-es/snowy/gm_key $HOME/.gm_key`



# Core code snippets 

<details markdown='1'><summary>01_DNA_assembly.sh</summary> 

```bash
export JOBDIR=/home/isamaru/genome-analysis/DNA_analysis/01_DNA_assembly
cd $JOBDIR
flye --nano-raw $JOBDIR/chr3_clean_nanopore.fq.gz --out-dir $JOBDIR --threads 8 --resume
```


 </details>
<details markdown='1'><summary>02_DNA_preprocessing.sh</summary>

```bash
export JOBDIR=/home/isamaru/genome-analysis/DNA_analysis/02_DNA_preprocessing
cd $JOBDIR
#Evaluate as  single end 
#fastqc $JOBDIR/output_trimmed_1U.fastq.gz -o $JOBDIR
#Evaluate as pair end
fastqc output_forward_paired.fastq.gz output_reverse_paired.fastq.gz -o $JOBDIR

```

</details>


<details markdown='1'><summary>03_DNA_ilumina_alignment.sh</summary> 

```bash
# Your commands

export JOBDIR=/home/isamaru/genome-analysis/DNA_analysis/01_DNA_assembly
cd $JOBDIR

bwa index assembly.fasta 

bwa mem -t 8 assembly.fasta chr3_illumina_R1.fastq.gz chr3_illumina_R2.fastq.gz | samtools sort -@ 8 -o /aligned.bam
samtools index aligned.bam  # Required for Pilon

```

 </details>


<details markdown='1'><summary>04_DNA_polish_with_short_reads.sh</summary> 

```bash
# Your commands

export JOBDIR=/home/isamaru/genome-analysis/DNA_analysis/01_DNA_assembly
cd $JOBDIR
java -jar $PILON_HOME/pilon.jar 
--genome assembly.fasta
--bam aligned.bam\
--output polished_assembly \
--threads 8 \
--changes


```

</details>

<details markdown='1'><summary>05_DNA_trimming_illumina.sh</summary> 

```bash

# Your commands
export JOBDIR=/home/isamaru/genome-analysis/DNA_analysis/02_DNA_preprocessing
cd $JOBDIR
java -jar $TRIMMOMATIC_HOME/trimmomatic.jar SE -threads 2 $JOBDIR/chr3_illumina_R1.fastq.gz $JOBDIR//output_trimmed_1U.fastq.gz ILLUMINACLIP:$TRIMMOMARIC_HOME/adapters/TruSeq3-SE:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MAXINFO:120:0.7 MINLEN:36


```

</details>

<details markdown='1'><summary>06_DNA_evaluatuation_busco.sh</summary> 

```bash

# Your commands
export JOBDIR=/home/isamaru/genome-analysis/DNA_analysis/03_DNA_evaluation/03_2_busco
export SEQUENCE=/home/isamaru/genome-analysis/DNA_analysis/01_DNA_assembly/polished_assembly.fasta
cd $JOBDIR

#Set up august 
source $AUGUSTUS_CONFIG_COPY

busco -i $SEQUENCE -m genome -o $JOBDIR -l $BUSCO_LINEAGE_SETS/embryophyta_odb10 -c 2 -f 

```

 </details>

<details markdown='1'><summary>07_DNA_scaffold_markup_duplicated.sh</summary> 

```bash
export REFERENCE=/home/isamaru/genome-analysis/DNA_analysis/01_DNA_assembly/polished_assembly.fasta

export JOBDIR=/home/isamaru/genome-analysis/DNA_analysis/04_DNA_scaffolding

cd $JOBDIR
# Align Hi-C reads
bwa mem -t 8 $REFERENCE chr3_hiC_R1.fastq.gz chr3_hiC_R2.fastq.gz | \
samtools view -@ 8 -b -o hic_aligned.bam

# Sort by name
samtools sort -@ 8 -n -o hic_name_sorted.bam hic_aligned.bam

# Mark duplicates
samtools collate -@ 8 -O -u hic_name_sorted.bam | \
samtools fixmate -@ 8 -m -u - - | \
samtools sort -@ 8 -u - | \
samtools markdup -@ 8 - hic_markdup.bam

# Index
samtools index -@ 8 hic_markdup.bam

```
 </details>

<details markdown='1'><summary>08_DNA_scaffold_yahs.sh</summary> 

```bash
# Set paths
export ASSEMBLY="/home/isamaru/genome-analysis/DNA_analysis/01_DNA_assembly/polished_assembly.fasta"
export BAM="/home/isamaru/genome-analysis/DNA_analysis/04_DNA_scaffolding/hic_markdup.bam"
export YAHSPATH="/home/isamaru/genome-analysis/code/yahs/yahs"
export OUTDIR="/home/isamaru/genome-analysis/DNA_analysis/04_DNA_scaffolding/scaffolds"

# Run YaHS
$YAHSPATH -o $OUTDIR -l 30 $ASSEMBLY $BAM


```


</details>

<details markdown='1'><summary>09_DNA_scaffold_juicer.sh</summary> 

```bash

# STEP 1: Generate sorted alignment file for juicer_tools

#${YAHSDIR}/juicer pre $BIN $AGP $FAI | \
   # sort -k2,2d -k6,6d -T ./ --parallel=8 -S32G | \
  #  awk 'NF' > alignments_sorted.txt.part && \
 #   mv alignments_sorted.txt.part alignments_sorted.txt

# STEP 2: Create scaffold size file (required by juicer_tools)

#cut -f1,2 $SCA/scaffolds_scaffolds_final.fa > scaffolds_final.chrom.#sizes

# STEP 3: Generate .hic file
java -Xmx32G -jar $JUICER_TOOLS pre \
    alignments_sorted.txt out.hic.part scaffolds_final.chrom.sizes && \
    mv out.hic.part yahs_output.hic

```


 </details>
<details markdown='1'><summary>10_DNA_annotation_maskscaffold.sh </summary>

```bash

export SCA=/home/isamaru/genome-analysis/DNA_analysis/04_DNA_scaffolding/scaffolds_scaffolds_final.fa
export OUTDIR=/home/isamaru/genome-analysis/DNA_analysis/05_DNA_annotation
module load boiinfo-tools RepeatMasker/4.1.5

RepeatMasker -pa 4 -xsmall -dir $OUTDIR $SCA

```

</details>
<details markdown='1'><summary>11_RNA_mapping.sh</summary>

```bash

GENOME=/home/isamaru/genome-analysis/DNA_analysis/05_DNA_annotation

#hisat2-build -p 16 "$GENOME"/scaffolds_scaffolds_final.fa.masked "$GENOME"/hisat2/index

DATA=/home/isamaru/genome-analysis/RNA_analysis/01_RNA_mapping
OUT=/proj/uppmax2025-3-3/nobackup/work/isamaru/hisat2
INDEX="$GENOME"/hisat2/index

hisat2 -p 8 -x "$INDEX" -1 "$DATA"/Control_1_f1.fq.gz -2 "$DATA"/Control_1_r2.fq.gz -S "$OUT"/control_1.sam 
hisat2 -p 8 -x "$INDEX" -1 "$DATA"/Control_2_f1.fq.gz -2 "$DATA"/Control_2_r2.fq.gz -S "$OUT"/control_2.sam 
hisat2 -p 8 -x "$INDEX" -1 "$DATA"/Control_3_f1.fq.gz -2 "$DATA"/Control_3_r2.fq.gz -S "$OUT"/control_3.sam 

hisat2 -p 8 -x "$INDEX" -1 "$DATA"/Heat_treated_42_12h_1_f1.fq.gz -2 "$DATA"/Heat_treated_42_12h_1_r2.fq.gz -S "$OUT"/heat_treated_1.sam 
hisat2 -p 8 -x "$INDEX" -1 "$DATA"/Heat_treated_42_12h_2_f1.fq.gz -2 "$DATA"/Heat_treated_42_12h_2_r2.fq.gz -S "$OUT"/heat_treated_2.sam 
hisat2 -p 8 -x "$INDEX" -1 "$DATA"/Heat_treated_42_12h_3_f1.fq.gz -2 "$DATA"/Heat_treated_42_12h_3_r2.fq.gz -S "$OUT"/heat_treated_3.sam

cd "$OUT"
# Convert and sort SAM files to BAM
samtools sort -@ 4 -o control_1.sorted.bam control_1.sam
samtools sort -@ 4 -o control_2.sorted.bam control_2.sam
samtools sort -@ 4 -o control_3.sorted.bam control_3.sam
samtools sort -@ 4 -o heat_treated_1.sorted.bam heat_treated_1.sam
samtools sort -@ 4 -o heat_treated_2.sorted.bam heat_treated_2.sam
samtools sort -@ 4 -o heat_treated_3.sorted.bam heat_treated_3.sam

# Index BAM files
samtools index control_1.sorted.bam
samtools index control_2.sorted.bam
samtools index control_3.sorted.bam
samtools index heat_treated_1.sorted.bam
samtools index heat_treated_2.sorted.bam
samtools index heat_treated_3.sorted.bam

## REMOVE .sam files when finished 
rm *.sam 

```

</details>

<details markdown='1'><summary>12_DNA_annotation_breaker.sh</summary>

```bash
GENOME=/home/isamaru/genome-analysis/DNA_analysis/05_DNA_annotation/scaffolds_scaffolds_final.fa.masked
BAM=/proj/uppmax2025-3-3/nobackup/work/isamaru/hisat2
OUT=/home/isamaru/genome-analysis/DNA_analysis/05_DNA_annotation
PROT=/proj/uppmax2025-3-3/Genome_Analysis/4_Zhou_2023/embryophyte_proteomes.faa
cd "$OUT"

#Delete dir from prev run
rm -rf braker

braker.pl --cores=16 \
--AUGUSTUS_CONFIG_PATH=$OUT/augustus_config \
--AUGUSTUS_BIN_PATH=/sw/bioinfo/augustus/3.4.0/snowy/bin \
--AUGUSTUS_SCRIPTS_PATH=/sw/bioinfo/augustus/3.4.0/snowy/scripts \
--GENEMARK_PATH=/sw/bioinfo/GeneMark/4.68-es/snowy \
--genome=$GENOME \
--bam=$BAM/control_1.sorted.bam,$BAM/control_2.sorted.bam,$BAM/control_3.sorted.bam \
--prot_seq=$PROT \
--gff3 \
--etpmode \
--softmasking


```

</details>

<details markdown='1'><summary>13_DGE_eggnogmapper.sh</summary>

```bash
GFF3=/home/isamaru/genome-analysis/DNA_analysis/05_DNA_annotation/braker/braker.gff3
PROTEINS=/home/isamaru/genome-analysis/DNA_analysis/05_DNA_annotation/braker/proteins.fa
OUT_DIR=/home/isamaru/genome-analysis/DNA_analysis/07_differential_expression

emapper.py \
    --cpu 8 \
    --itype proteins \
    -i $PROTEINS \
    --decorate_gff $GFF3 \
    --decorate_gff_ID_field ID \
    -o differential-expression \
    --output_dir $OUT_DIR

```

</details>

<details markdown='1'><summary>14_featurecount.sh</summary>

```bash
BAM=/proj/uppmax2025-3-3/nobackup/work/isamaru/hisat2

featureCounts \
  -T 8 \
  -a /home/isamaru/genome-analysis/DNA_analysis/05_DNA_annotation/braker/braker.gtf \
  -o counts.txt \
  -g gene_id \
  -t exon \
  -p \
  -B \
  -C \
  $BAM/control_1.sorted.bam \
  $BAM/control_2.sorted.bam \
  $BAM/control_3.sorted.bam \
  $BAM/heat_treated_1.sorted.bam \
  $BAM/heat_treated_2.sorted.bam \
  $BAM/heat_treated_3.sorted.bam


```

</details>

<details markdown='1'><summary>15_evaluation_merqury.sh</summary>

```bash
OUT_DIR="/home/isamaru/genome-analysis/DNA_analysis/03_DNA_evaluation"
TOOLS_SIF="/proj/uppmax2025-3-3/Genome_Analysis/tools.sif"
DATABASE="$OUT_DIR/merqury_database"
ASSEMBLY_DIR="/home/isamaru/genome-analysis/DNA_analysis/01_DNA_assembly"
CLEAN_NP="$ASSEMBLY_DIR/chr3_clean_nanopore.fq.gz"
UNPOLISHED="$ASSEMBLY_DIR/assembly.fasta"
POLISHED="$ASSEMBLY_DIR/polished_assembly.fasta"

mkdir -p "${DATABASE}"

singularity exec "${TOOLS_SIF}" FastK -t -T4 -k15 -N"/home/isamaru/genome-analysis/DNA_analysis/03_DNA_evaluation/merqury_database/nanopore_db" "${CLEAN_NP}"

echo 'Database created'

singularity exec "${TOOLS_SIF}" MerquryFK "/home/isamaru/genome-analysis/DNA_analysis/03_DNA_evaluation/merqury_database/nanopore_db" "/home/isamaru/genome-analysis/DNA_analysis/01_DNA_assembly/assembly.fasta" "${OUT_DIR}/unpolished_eval"

echo 'Unpolished evaluation finished'

singularity exec "${TOOLS_SIF}" MerquryFK "/home/isamaru/genome-analysis/DNA_analysis/03_DNA_evaluation/merqury_database/nanopore_db" "/home/isamaru/genome-analysis/DNA_analysis/01_DNA_assembly/polished_assembly.fasta" "${OUT_DIR}/polished_eval"

echo 'Polished evaluation finished'

singularity exec "${TOOLS_SIF}" MerquryFK "/home/isamaru/genome-analysis/DNA_analysis/03_DNA_evaluation/merqury_database/nanopore_db" "/home/isamaru/genome-analysis/DNA_analysis/04_DNA_scaffolding/scaffolds_scaffolds_final.fa" "${OUT_DIR}/scaffold_eval"

```

</details>


# Workflow 

![worlflow](https://github.com/user-attachments/assets/dbb643b9-7ebb-4fca-a48d-200f78beef38)


https://lucid.app/lucidspark/ef1241ec-ef92-4809-b7fb-f7ddc083b7bf/edit?beaconFlowId=60D073C19D184023&invitationId=inv_4350a28b-7448-4513-806d-59d2991f102c&page=0_0#