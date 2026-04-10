# Research Article --- RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum
### https://pubmed.ncbi.nlm.nih.gov/29162049/ 

## Project Overview
In this project, I will analyze RNA-seq and Tn-seq data from vancomycin-resistant *Enterococcus faecium*. The goal is to identify genes that are important for bacterial growth and survival in human serum compared to rich medium conditions. This project is based on the selected research paper and will help me understand how sequencing data can be used to study gene function and antibiotic resistance.

### Goals
- Understand the biological question of the paper  
- Identify genes that are differentially expressed between human serum and rich medium  
- Identify genes important for bacterial fitness using Tn-seq data  
- Explore how *E. faecium* adapts to host conditions  
- Relate results to antibiotic resistance  

## Research Question

- Which genes are differentially expressed in Enterococcus faecium when grown in human serum compared to rich medium?
- Which genes are essential for survival in human serum based on Tn-seq data?
- What biological pathways contribute to virulence and adaptation?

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

## Checkpoints

- After QC: Verify read quality is acceptable
- After assembly: Check N50 and contig number (QUAST)
- After BUSCO: Ensure high completeness
- After annotation: Confirm genes are predicted
- After RNA-seq: Validate count matrix
- After DESeq2: Check significant genes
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

<img width="1024" height="1536" alt="project plan flowchart" src="https://github.com/user-attachments/assets/1c686abc-6c74-4742-a2a7-f7710888e8ed" />

## Input and Output

| Step | Input | Output |
|------|------|--------|
| QC | FASTQ files | Quality reports |
| Assembly | Trimmed reads | Genome (FASTA) |
| Evaluation | Genome | Metrics (N50, BUSCO) |
| Annotation | Genome | GFF, protein sequences |
| RNA-seq | Reads + genome | Count matrix |
| Tn-seq | Reads + genome | Essential genes |
---

## Time frame (Weeks)

| Week | Task |
|------|------|
| Week 1 | Read and understand paper |
|        | set up GitHub and UPPMAX  |
| Week 2 | Quality control and preprocessing |
| Week 3 | Genome assembly and evaluation |
| Week 4 | RNA-seq alignment and differential expression analysis |
| Week 5 | Tn-seq analysis and interpretation |
| Week 6 | Finalize results and documentation |

## Execution Plan (Estimated Runtime)

| Step | Analysis | Tools | Estimated Time | When (Week) | Notes |
|------|----------|-------|----------------|-------------|------|
| B1 | Quality Control (before trimming) | FastQC + MultiQC | ~1h | Week 2 | Check initial read quality |
| B1 | Trimming | Trimmomatic | ~1h | Week 2 | Remove adapters & low-quality bases |
| B1 | QC (after trimming) | FastQC + MultiQC | ~30 min | Week 2 | Confirm quality improved |
| B2 | Genome Assembly | Flye | ~5h | Week 3 | May take longer if errors occur |
| B2 | Polishing | BWA + Pilon | ~12h | Week 3 | Run after assembly |
| B3 | Assembly Evaluation | QUAST | <15 min | Week 3 | Check assembly stats |
| B3 | Completeness Check | BUSCO | ~1h | Week 3 | Evaluate gene completeness |
| B3 | Genome Comparison | MUMmerplot | ~5 min | Week 3 | Visual comparison |
| B4 | Annotation | Prokka | <5 min | Week 4 | Predict genes |
| B4 | Functional Annotation | eggNOGmapper | ~13h | Week 4 | Long step, may take overnight |
| B5A | RNA-seq Mapping | BWA + SAMtools | ~2–5h | Week 4–5 | Align reads to genome |
| B5A | Read Counting | HTSeq | ~2–7h | Week 5 | Generate count data |
| B5A | Differential Expression | DESeq2 | ~1h | Week 5 | Identify DE genes |
| B5B | Tn-seq Analysis | TRANSIT | ~1–2h | Week 5 | Identify essential genes |
| B6 | Visualization | IGV / BLAST | ~1–2h | Week 6 | Inspect results |
| Final | Interpretation & Writing | — | — | Week 6 | Compare results with paper |

## Computational Environment

- Analyses will be performed on UPPMAX (Pelle cluster)
- Long-running jobs will be submitted using SLURM
- Multi-core usage will be applied where possible

## Notes

- The weekly plan follows the course schedule and ensures steady progress.
- The estimated times show how long each step may take when running the analysis.
- Some steps may take longer due to errors or re-running analyses.
- Longer analyses are expected to run overnight.
---

## Potential Challenges

- Long runtime for eggNOGmapper and Pilon
- Possible errors in assembly or mapping
- Large file sizes (BAM files)
- Need to re-run steps if results are incorrect
---
## Data management plan
- Raw data will be stored in the `data/` folder  
- Processed results will be stored in `results/`  
- Scripts and commands will be stored in `code/`  
- Analysis steps will be documented in `analyses/`  
- Large sequencing files will be handled on UPPMAX and not uploaded to GitHub  
