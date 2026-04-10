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

The analysis will follow these steps in the correct order:

1. Quality control of raw reads (FastQC)  
   - Input: raw FASTQ files  
   - Output: quality reports (.html)  
   - Time: few minutes  

2. Genome assembly (Flye)  
   - Input: long-read sequencing data (PacBio)  
   - Output: assembled genome (.fasta)  
   - Time: several hours  

3. Assembly evaluation (QUAST, BUSCO)  
   - Input: assembled genome  
   - Output: quality metrics and reports  
   - Time: ~1–2 hours  

4. Genome annotation (Prokka)  
   - Input: assembled genome  
   - Output: annotated genome (.gff, .faa)  
   - Time: <1 hour  

5. RNA-seq analysis  
   - Mapping reads (BWA)  
   - Counting reads (HTSeq / FeatureCounts)  
   - Differential expression (DESeq2)  
   - Time: several hours  

6. Tn-seq analysis  
   - Mapping reads (BWA + Samtools)  
   - Identify essential genes (TRANSIT)  
   - Time: ~1–2 hours  

7. Interpretation of results  
   - Compare gene expression and fitness results  
   - Relate findings to survival in human serum and antibiotic resistance  

---

## Workflow diagram

Raw data (.fastq.gz)
        |
        v
[QC & Trimming ~1h]
FastQC → Trimmomatic → FastQC
        |
        v
[Genome Assembly ~5–10h]
Flye (long-read assembly)
        |
        v
[Polishing ~10–12h]
BWA + Pilon
        |
        v
[Assembly Evaluation ~2h]
QUAST + BUSCO
        |
        v
[Annotation <1h]
Prokka
        |
        v
 -------------------------------
 |                             |
 v                             v
[RNA-seq ~10–20h]         [Tn-seq ~1–2h]
BWA → HTSeq → DESeq2      BWA → TRANSIT
 |                             |
 -------------+----------------
              |
              v
        [Interpretation]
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
