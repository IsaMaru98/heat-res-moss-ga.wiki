## Paper Summary

[Heat Stress Response Mechanisms in Niphotrichum japonicum](https://www.notion.so/Heat-Stress-Response-Mechanisms-in-Niphotrichum-japonicum-1c89d08fed7280009bbbfaf4200bf0ad?pvs=21)

# Paper IV - Genome Analysis Project Plan

## Project Overview

Analysis of the Niphotrichum japonicum genome and transcriptome to understand heat stress responses in mosses, based on Zhou et al. 2023. The project involves genome assembly, annotation, and differential expression analysis to identify genes involved in heat tolerance mechanisms.

[Project plan diagram](https://lucid.app/lucidspark/a167fb8a-5fdc-4951-bfa3-f6ba8d148bf2/edit?beaconFlowId=E11778094244A833&invitationId=inv_aad7f143-fbf8-460b-8b0a-ae09fe404c8b&page=0_0#)

![GA_project_plan.png](https://github.com/IsaMaru98/heat-res-moss-ga/blob/main/img/GA_project_plan.png)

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
- RNA mapping:
    - STAR: 15 MIN 8 CORES
        
        "it detects splice-junctions between exons and fusion reads." 
        
- ⏰Differential expression:
    - FeatureCounts: 12h 1 core to map 6 RNA samples and to count

## Timeline & Checkpoints
✅ Complete 

🕛 In progress

| Week | Time Estimate | Tasks | Tools | Checkpoints | Status |
|------|---------------|--------|--------|-------------|---------|
| 1 | 4h | Project planning and data preprocessing | GIT HUB WIKI/NOTION/FastQC | 03/4 | ✅ |
| 2 | 20h | Genome assembly| Flye (4 cores) | 07/04 - 10/04 | ✅ |
| 3 | 6h | Assembly quality assessment/polishment and annotation | QUAST/BUSCO/Pilon (2cores)/BRAKER2 (16 cores) | 22/04 |🕛 |
| 4 |Annotation | /BRAKER2 (16 cores)|25/04
| 5 | 1h | ➕ Scaffolding Assembly | Yahs (4 cores) | 2/05 | |
| 6 | 20h | RNA mapping and Diferential expression | STAR (8cores)/FeatureCounts(1core)| 09/5 | |
| 7 | 8h | Result interpretation and documentation | | 22/5 | |

## Long-running Jobs Strategy

- Resource Management for Intensive Tasks
    - Flye assembly: Submit as batch job (~5h, 16 cores)
    - Pilon polishing: Batch job (~12h, 2 cores)
    - BRAKER2 annotation: Batch job (~3h, 16 cores)
    - Write batch scripts during the waiting times and run long process overnight

## Data Management Plan

**Storage Strategy:**

- Raw data: Create symbolic links to project directory
- Working directory organization:
    - DNA_analysis/
        -01_DNA_assembly/
        - 02_DNA_preprocessing/
        - 03_DNA_evaluation/
    - RNA_analysis/
        - 01_RNA_mapping/

### Space Management
- Compress intermediate files when possible
- Clean up unnecessary files regularly

### References
Zhou, X., Peng, T., Zeng, Y., Cai, Y., Zuo, Q., Zhang, L., Dong, S., & Liu, Y. (2023). Chromosome-level genome assembly of Niphotrichum japonicum provides new insights into heat stress responses in mosses. Frontiers in Plant Science, 14, 1271357. https://doi.org/10.3389/fpls.2023.1271357