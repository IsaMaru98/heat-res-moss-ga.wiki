<h2>Paper Summary</h2>
<p><a href="https://www.notion.so/Heat-Stress-Response-Mechanisms-in-Niphotrichum-japonicum-1c89d08fed7280009bbbfaf4200bf0ad?pvs=21">Heat Stress Response Mechanisms in Niphotrichum japonicum</a></p>
<h1>Paper IV - Genome Analysis Project Plan</h1>
<h2>Project Overview</h2>
<p>Analysis of the Niphotrichum japonicum genome and transcriptome to understand heat stress responses in mosses, based on Zhou et al. 2023. The project involves genome assembly, annotation, and differential expression analysis to identify genes involved in heat tolerance mechanisms.</p>
<p><a href="https://lucid.app/lucidspark/a167fb8a-5fdc-4951-bfa3-f6ba8d148bf2/edit?beaconFlowId=E11778094244A833&amp;invitationId=inv_aad7f143-fbf8-460b-8b0a-ae09fe404c8b&amp;page=0_0#">https://lucid.app/lucidspark/a167fb8a-5fdc-4951-bfa3-f6ba8d148bf2/edit?beaconFlowId=E11778094244A833&amp;invitationId=inv_aad7f143-fbf8-460b-8b0a-ae09fe404c8b&amp;page=0_0#</a></p>
<p><img src="attachment:a8075f51-d5f0-4492-8f91-f236d33b39a6:GA_project_plan.png" alt="GA_project_plan.png"></p>
<h2>Goals</h2>
<ul>
<li>Assemble the chromosome 3 of the <em>N. japonicum</em> genome using Nanopore and Illumina data</li>
<li>Perform an Assembly quality assessment</li>
<li>Perform an structural and functional annotation</li>
<li>Perform a differential expression analysis</li>
</ul>
<h3>Extra analysis</h3>
<ul>
<li>Evaluate the assambly with Merqury.</li>
<li>Perform a scaffold assembly with Hi-C data</li>
</ul>
<h3>Sample Information</h3>
<ul>
<li>Organism: Niphotrichum japonicum (moss)</li>
<li>Tissue: Whole plant material</li>
<li>Conditions: Control and heat stress treatments</li>
</ul>
<h3>Data Types</h3>
<ul>
<li>Nanopore long reads for genome assembly</li>
<li>Illumina short reads for genome polishing</li>
<li>Illumina RNA-seq data from heat stress experiments</li>
</ul>
<h2>Analysis Pipeline &amp; Software</h2>
<p>⏰ time consuming</p>
<p>➕ extra analysis</p>
<h3>DNA Analysis</h3>
<ul>
<li>
<p>Read preprocessing:</p>
<ul>
<li>FastQC: check the quality of short reads</li>
<li>⏰Trimmomatic: trim and remove adapters from Illumina reads</li>
</ul>
</li>
<li>
<p>⏰Genome assembly: Flye or Canu</p>
<ul>
<li>Flye: 5 hours 16 cores</li>
<li>Canu: 17 hours 4 cores</li>
</ul>
</li>
<li>
<p>Assembly polishing:</p>
<ul>
<li>Pilon: 12h 2 cores</li>
</ul>
</li>
<li>
<p>Quality assessment:</p>
<p>Input is a fasta file</p>
<ul>
<li>
<p>BUSCO</p>
<p><a href="https://busco.ezlab.org/busco_userguide.html">https://busco.ezlab.org/busco_userguide.html</a></p>
</li>
<li>
<p>QUAST</p>
<p><a href="http://quast.sourceforge.net/docs/manual.html">http://quast.sourceforge.net/docs/manual.html</a></p>
</li>
<li>
<p>➕Merqury</p>
<p><a href="https://github.com/thegenemyers/MERQURY.FK">https://github.com/thegenemyers/MERQURY.FK</a></p>
</li>
</ul>
</li>
<li>
<p>Annotation:</p>
<ul>
<li>BRAKER2: 3h 16 cores</li>
</ul>
</li>
<li>
<p>➕ Scaffolding Assembly</p>
<ul>
<li>Yahs: 1 h (4 cores)</li>
</ul>
</li>
</ul>
<h3>RNA analysis</h3>
<ul>
<li>
<p>⏰ RNA assembly:</p>
<ul>
<li>Trinity: 5,5 h 4 cores</li>
</ul>
</li>
<li>
<p>Assembly evaluation</p>
<ul>
<li>BUSCO</li>
</ul>
</li>
<li>
<p>Annotation</p>
<ul>
<li>BRAKER2: 20 mins</li>
</ul>
</li>
<li>
<p>RNA mapping:</p>
<ul>
<li>
<p>STAR: 15 MIN 8 CORES</p>
<p>it detects splice-junctions between exons and fusion reads.</p>
</li>
</ul>
</li>
<li>
<p>⏰Differential expression:</p>
<ul>
<li>FeatureCounts: 12h 1 core to map 6 RNA samples and to count</li>
</ul>
</li>
</ul>
<h2>Timeline &amp; Checkpoints</h2>

Week | Tasks | Time Estimate | Checkpoints
-- | -- | -- | --
1 | Project planning and data preprocessing | 4h | 03/4
2 | Genome assembly and polishing | 20h | 07/04 - 10/04
3 | Assembly quality assessment and annotation | 6h | 22/04
4 | ➕ Scaffolding Assembly | 1h | 2/05
5 | RNA-seq analysis and differential expression | 20h | 09/5
6 | Result interpretation and documentation | 8h | 22/5


<h2>Long-running Jobs Strategy</h2>
<ul>
<li>Resource Management for Intensive Tasks
<ul>
<li>Flye assembly: Submit as batch job (~5h, 16 cores)</li>
<li>Pilon polishing: Batch job (~12h, 2 cores)</li>
<li>BRAKER2 annotation: Batch job (~3h, 16 cores)
<ul>
<li>RNA
<ul>
<li>Assembly batch 5.5 hours 4 cores</li>
</ul>
</li>
</ul>
</li>
<li>Write batch scripts during the waiting times and run long process overnight</li>
</ul>
</li>
</ul>
<h2>Data Management Plan</h2>
<p><strong>Storage Strategy:</strong></p>
<ul>
<li>Raw data: Create symbolic links to project directory</li>
<li>Working directory organization:
<ul>
<li>DNA_analysis/
<ul>
<li>01_DNA_preprocessing/</li>
<li>02_DNA_assembly/</li>
<li>03_DNA_annotation/</li>
</ul>
</li>
<li>RNA_analysis/
<ul>
<li>01_RNA_assembly/</li>
<li>02_RNA_annotation/</li>
</ul>
</li>
</ul>
</li>
</ul>
<h3>Space Management</h3>
<ul>
<li>Monitor storage usage with 'uquota'</li>
<li>Store large files (BAM, assembly) in project directory</li>
<li>Compress intermediate files when possible</li>
<li>Clean up unnecessary files regularly</li>
</ul>
<!-- notionvc: 446a7a53-6ea3-4379-85e2-95347f681394 -->## Paper Summary

[[Heat Stress Response Mechanisms in Niphotrichum japonicum](https://www.notion.so/Heat-Stress-Response-Mechanisms-in-Niphotrichum-japonicum-1c89d08fed7280009bbbfaf4200bf0ad?pvs=21)](https://www.notion.so/Heat-Stress-Response-Mechanisms-in-Niphotrichum-japonicum-1c89d08fed7280009bbbfaf4200bf0ad?pvs=21)

# Paper IV - Genome Analysis Project Plan

## Project Overview

Analysis of the Niphotrichum japonicum genome and transcriptome to understand heat stress responses in mosses, based on Zhou et al. 2023. The project involves genome assembly, annotation, and differential expression analysis to identify genes involved in heat tolerance mechanisms.

https://lucid.app/lucidspark/a167fb8a-5fdc-4951-bfa3-f6ba8d148bf2/edit?beaconFlowId=E11778094244A833&invitationId=inv_aad7f143-fbf8-460b-8b0a-ae09fe404c8b&page=0_0#

![GA_project_plan.png](attachment:a8075f51-d5f0-4492-8f91-f236d33b39a6:GA_project_plan.png)

## Goals

- Assemble the chromosome 3 of the *N. japonicum* genome using Nanopore and Illumina data
- Perform an Assembly quality assessment
- Perform an structural and functional annotation
- Perform a differential expression analysis

### Extra analysis

- Evaluate the assambly with Merqury.
- Perform a scaffold assembly with Hi-C data

### Sample Information

- Organism: Niphotrichum japonicum (moss)
- Tissue: Whole plant material
- Conditions: Control and heat stress treatments

### Data Types

- Nanopore long reads for genome assembly
- Illumina short reads for genome polishing
- Illumina RNA-seq data from heat stress experiments

## Analysis Pipeline & Software

⏰ time consuming 

➕ extra analysis 

### DNA Analysis

- Read preprocessing:
    - FastQC: check the quality of short reads
    - ⏰Trimmomatic: trim and remove adapters from Illumina reads
- ⏰Genome assembly: Flye or Canu
    - Flye: 5 hours 16 cores
    - Canu: 17 hours 4 cores
- Assembly polishing:
    - Pilon: 12h 2 cores
- Quality assessment:
    
    Input is a fasta file 
    
    - BUSCO
        
        https://busco.ezlab.org/busco_userguide.html
        
    - QUAST
        
        http://quast.sourceforge.net/docs/manual.html
        
    - ➕Merqury
        
        https://github.com/thegenemyers/MERQURY.FK
        
- Annotation:
    - BRAKER2: 3h 16 cores
- ➕ Scaffolding Assembly
    - Yahs: 1 h (4 cores)

### RNA analysis

- ⏰ RNA assembly:
    - Trinity: 5,5 h 4 cores
- Assembly evaluation
    - BUSCO
- Annotation
    - BRAKER2: 20 mins
- RNA mapping:
    - STAR: 15 MIN 8 CORES
        
        it detects splice-junctions between exons and fusion reads. 
        
- ⏰Differential expression:
    - FeatureCounts: 12h 1 core to map 6 RNA samples and to count

## Timeline & Checkpoints

| **Week** | **Tasks** | **Time Estimate** | **Checkpoints**  |
| --- | --- | --- | --- |
| 1 | Project planning and data preprocessing | 4h | 03/4 |
| 2 | Genome assembly and polishing | 20h | 07/04 - 10/04 |
| 3 | Assembly quality assessment and annotation | 6h | 22/04 |
| 4 | ➕ Scaffolding Assembly  | 1h | 2/05 |
| 5 | RNA-seq analysis and differential expression | 20h | 09/5 |
| 6 | Result interpretation and documentation | 8h | 22/5 |

## Long-running Jobs Strategy

- Resource Management for Intensive Tasks
    - Flye assembly: Submit as batch job (~5h, 16 cores)
    - Pilon polishing: Batch job (~12h, 2 cores)
    - BRAKER2 annotation: Batch job (~3h, 16 cores)
        - RNA
            - Assembly batch 5.5 hours 4 cores
    - Write batch scripts during the waiting times and run long process overnight

## Data Management Plan

**Storage Strategy:**

- Raw data: Create symbolic links to project directory
- Working directory organization:
    - DNA_analysis/
        - 01_DNA_preprocessing/
        - 02_DNA_assembly/
        - 03_DNA_annotation/
    - RNA_analysis/
        - 01_RNA_assembly/
        - 02_RNA_annotation/

### Space Management

- Monitor storage usage with 'uquota'
- Store large files (BAM, assembly) in project directory
- Compress intermediate files when possible
- Clean up unnecessary files regularly