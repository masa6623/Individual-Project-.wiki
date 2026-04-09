# Project Plan

## Project Overview
In this project, I will analyze RNA-seq and Tn-seq data from vancomycin-resistant *Enterococcus faecium*. The goal is to identify genes that are important for bacterial growth and survival in human serum compared to rich medium conditions. This project is based on the selected research paper and will help me understand how sequencing data can be used to study gene function and antibiotic resistance.

### Goals
- Understand the biological question of the paper  
- Identify genes that are differentially expressed between human serum and rich medium  
- Identify genes important for bacterial fitness using Tn-seq data  
- Explore how *E. faecium* adapts to host conditions  
- Relate results to antibiotic resistance  

### Type of sample
- Bacterial samples (*Enterococcus faecium*, strain E745)  

### Type of data
- RNA-seq data (gene expression)  
- Tn-seq data (gene fitness)  

---

## Which analyses / softwares
The following tools will be used:

- FastQC → quality control of reads  
- Trimmomatic → trimming low-quality reads  
- Flye → genome assembly (long reads)  
- QUAST → assembly evaluation  
- Prokka → genome annotation  
- BWA → read alignment  
- Samtools → processing alignment files  
- FeatureCounts / HTSeq → read counting  
- DESeq2 → differential expression analysis  

---

## Workflow
The analysis will follow these steps:

1. Perform quality control of sequencing reads (FastQC)  
2. Trim reads if necessary  
3. Assemble the genome using long-read data (PacBio)  
4. Evaluate the assembly quality (QUAST)  
5. Perform genome annotation (Prokka)  
6. Map RNA-seq reads to the assembled genome (BWA)  
7. Count reads and perform differential expression analysis (DESeq2)  
8. Analyze Tn-seq data to identify genes important for bacterial fitness  
9. Interpret results in relation to survival in human serum and antibiotic resistance  

---

## Time frame

| Week | Task |
|------|------|
| Week 1 | Read paper, set up GitHub and UPPMAX |
| Week 2 | Quality control and preprocessing |
| Week 3 | Genome assembly and evaluation |
| Week 4 | RNA-seq alignment and differential expression |
| Week 5 | Tn-seq analysis and interpretation |
| Week 6 | Finalize results and documentation |

### Week 1
- Read and understand the research paper  
- Set up GitHub and UPPMAX  

### Week 2
- Perform quality control and preprocessing  

### Week 3
- Genome assembly and evaluation  

### Week 4
- RNA-seq alignment and differential expression analysis  

### Week 5
- Tn-seq analysis and biological interpretation  

### Week 6
- Finalize results and complete documentation  

---

## Data management plan
- Raw data will be stored in the `data/` folder  
- Processed results will be stored in `results/`  
- Scripts and commands will be stored in `code/`  
- Analysis steps will be documented in `analyses/`  
- Large sequencing files will be handled on UPPMAX and not uploaded to GitHub  
