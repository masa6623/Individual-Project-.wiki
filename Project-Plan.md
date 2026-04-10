# Research Article --- RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum
### https://pubmed.ncbi.nlm.nih.gov/29162049/ 

### Structure 
- Project Overview
- Goals
- Research Question
- Type of Sample
- Type of Data
- Tools / Softwares
- Checkpoints 
- Workflow
- Workflow Diagram
- Time Frame
- Execution Plan
- Data Management Plan

## Project Overview
In this project, I will analyze RNA-seq and Tn-seq data from vancomycin-resistant *Enterococcus faecium*. The aim of this project is to identify genes that are important for bacterial growth and survival in human serum compared to rich medium conditions. This project will help in understanding the molecular mechanisms underlying bacterial adaptation to host environments. It is based on the selected research paper and will help me understand how sequencing data can be used to study gene function and antibiotic resistance.

## Goals
- Understand the biological mechanisms of Enterococcus faecium adaptation to human serum
- Identify genes that are differentially expressed between human serum and rich medium  
- Identify genes important for bacterial fitness using Tn-seq data  
- Explore how *E. faecium* adapts to host conditions  
- Relate results to antibiotic resistance  

## Research Question

- Which genes are differentially expressed in Enterococcus faecium when grown in human serum compared to rich medium , as determined by RNA-seq analysis?
- Which genes are essential for survival in human serum based on Tn-seq data?
- What biological pathways are involved in adaptation to host conditions?
These questions will be addressed using genome assembly, RNA-seq differential expression analysis, and Tn-seq fitness analysis.

## Type of sample
- Bacterial samples (*Enterococcus faecium*, strain E745)  

## Type of Data

- Organism: Enterococcus faecium (vancomycin-resistant strain)

- Data types:
  - RNA-seq (gene expression analysis)
  - Tn-seq (fitness/essential gene analysis)
  - Genome sequencing data

- Sequencing technologies:
  - Short reads (Illumina)
  - Long reads (PacBio / Nanopore)

- Experimental conditions:
  - Human serum vs rich medium

- Replicates:
  - Multiple biological replicates per condition

- Reference genome:
  - E. faecium strain E745 (used for mapping and comparison)

## Tools / Softwares
The following tools will be used:

- FastQC → quality control of reads
- Trimmomatic → trimming low-quality reads
- Flye → genome assembly (long-read sequencing)
- QUAST → assembly evaluation
- BUSCO → genome completeness assessment
- MUMmerplot → genome comparison
- Prokka → genome annotation
- eggNOG-mapper → functional annotation
- BWA → read alignment
- SAMtools → processing alignment files
- HTSeq → read counting
- DESeq2 → differential expression analysis
- ABRicate → resistance gene detection
- MOB-suite → plasmid identification
- TRANSIT → Tn-seq analysis
- IGV → genome visualization
- BLAST → sequence comparison

## Checkpoints

- After QC: Verify read quality is acceptable
- After assembly: Check N50 and contig number (QUAST)
- After BUSCO: Ensure high completeness
- After annotation: Confirm genes are predicted
- After RNA-seq: Validate count matrix
- After DESeq2: Check significant genes

## Workflow

The analysis will follow these steps:

### 1. Quality control and trimming (FastQC + MultiQC, Trimmomatic)  
   - Raw sequencing reads are first checked for quality using FastQC and summarized with MultiQC.  
   - Low-quality bases and adapter sequences are removed using Trimmomatic.  
   - Quality is checked again after trimming to confirm improvement.  
   - Time: ~1 hour  

### 2. Genome assembly (Flye)  
   - Long-read sequencing data (PacBio/Nanopore) are assembled into a draft genome using Flye.  
   - Time: ~5 hours  

### 3. Genome polishing (BWA + Pilon)  
   - Short reads are aligned to the draft assembly using BWA.  
   - Pilon is used to correct errors and improve assembly accuracy.  
   - Time: ~10–12 hours  

### 4. Repeat masking (RepeatMasker)  
   - Repetitive regions in the genome are identified and masked to improve downstream analyses.  
   - Time: ~1 hour  

### 5. Assembly evaluation (QUAST, BUSCO, MUMmerplot)  
   - QUAST evaluates assembly statistics (e.g., N50, contig number).  
   - BUSCO assesses genome completeness.  
   - MUMmerplot compares the assembly to a reference genome.  
   - Time: ~2 hours  

### 6. Genome annotation (Prokka, eggNOG-mapper)  
   - Prokka predicts genes and generates annotation files.  
   - eggNOG-mapper assigns functional annotations and pathway information.  
   - MOB-suite and ABRicate are used to identify plasmids and resistance genes.  
   - Time: several hours  

### 7. RNA-seq analysis  
   - Genome index is built using BWA.  
   - RNA-seq reads are mapped to the genome using BWA and processed with SAMtools.  
   - HTSeq is used to count reads per gene.  
   - DESeq2 is used to identify differentially expressed genes.  
   - Time: ~10–20 hours  

### 8. Tn-seq analysis  
   - Tn-seq reads are mapped using BWA and processed with SAMtools.  
   - TRANSIT is used to identify essential genes and fitness differences.  
   - Time: ~1–2 hours  

### 9. Visualization  
   - Results are visualized using IGV, BLAST, and SAMtools.  
   - This step helps in interpreting genome structure, alignments, and gene expression patterns.  

### 10. Interpretation of results  
   - RNA-seq and Tn-seq results are compared to identify key genes involved in survival in human serum.  
   - Findings are related to bacterial adaptation and antibiotic resistance.  

## Workflow diagram

<img width="602" height="993" alt="workflow diagram" src="https://github.com/user-attachments/assets/ee7bd0cf-8db5-4087-b8a1-b4725d0019e4" />


## Input and Output
The following table summarizes the input and output of each analysis step.
| Step            | Input                                  | Output                                   |
|-----------------|----------------------------------------|------------------------------------------|
| QC              | Raw FASTQ files                        | Quality reports (FastQC, MultiQC)         |
| Trimming        | Raw FASTQ files                        | Trimmed reads (.fastq.gz)                |
| Assembly        | Long-read sequencing data              | Draft genome assembly (.fasta)           |
| Polishing       | Assembly + short reads                 | Polished genome                          |
| Evaluation      | Genome assembly                        | Metrics (N50, BUSCO, reports)            |
| Annotation      | Genome assembly                        | GFF, protein sequences, functional annotation |
| RNA-seq         | RNA-seq reads + genome                 | Count matrix, differential expression results |
| Tn-seq          | Tn-seq reads + genome                  | Essential genes / fitness results        |
| Visualization   | Genome + analysis results              | Visual outputs (IGV, plots, comparisons) |

## Time frame (Weeks)

| Week | Task |
|------|------|
| Week 1 | Read and understand paper |
|        | set up GitHub and UPPMAX  |
| Week 2 | Quality control and preprocessing |
| Week 3 | Genome assembly, polishing (BWA + Pilon) and evaluation |
| Week 4 | RNA-seq alignment and differential expression analysis |
| Week 5 | Tn-seq analysis and interpretation |
| Week 6 | Finalize results and documentation |

## Execution Plan (Estimated Runtime)

The execution plan outlines the expected runtime and order of each analysis step.

| Step | Analysis                         | Tools               | Estimated Time | When (Week) | Notes |
|------|----------------------------------|---------------------|----------------|-------------|-------|
| B1   | Quality Control (before trimming)| FastQC + MultiQC    | ~1h            | Week 2      | Check initial read quality |
| B1   | Trimming                         | Trimmomatic         | ~1h            | Week 2      | Remove adapters & low-quality bases |
| B1   | QC (after trimming)              | FastQC + MultiQC    | ~30 min        | Week 2      | Confirm quality improvement |
| B2   | Genome Assembly                  | Flye                | ~5h            | Week 3      | May take longer if errors occur |
| B2   | Repeat Masking                   | RepeatMasker        | ~40 min–1h     | Week 3      | Mask repetitive regions |
| B2   | Polishing                        | BWA + Pilon         | ~12h           | Week 3      | Run after assembly |
| B3   | Assembly Evaluation              | QUAST               | <15 min        | Week 3      | Check assembly statistics |
| B3   | Completeness Check               | BUSCO               | ~1h            | Week 3      | Evaluate gene completeness |
| B3   | Genome Comparison                | MUMmerplot          | ~5 min         | Week 3      | Visual comparison with reference |
| B4   | Annotation                       | Prokka              | <5 min         | Week 4      | Predict genes |
| B4   | Functional Annotation            | eggNOG-mapper       | ~13h           | Week 4      | Long step, may run overnight |
| B5A  | Genome Indexing                  | BWA index           | ~5 min         | Week 4      | Prepare genome for mapping |
| B5A  | RNA-seq Mapping                  | BWA + SAMtools      | ~2–5h          | Week 4–5    | Align reads to genome |
| B5A  | Read Counting                    | HTSeq               | ~2–7h          | Week 5      | Generate count matrix |
| B5A  | Differential Expression          | DESeq2              | ~1h            | Week 5      | Identify DE genes |
| B5B  | Tn-seq Analysis                  | TRANSIT             | ~1–2h          | Week 5      | Identify essential genes |
| B6   | Visualization                    | IGV / BLAST / SAMtools | ~1–2h       | Week 6      | Inspect and compare results |
| Final| Interpretation & Writing         | —                   | —              | Week 6      | Compare results with paper |

## Computational Environment
- Software will be run using modules or container environments (e.g., Singularity) where required
- Analyses will be performed on UPPMAX (Pelle cluster)
- Long-running jobs will be submitted using SLURM
- Multi-core usage will be applied where possible

## Notes
- The estimated times represent approximate runtimes and may vary depending on dataset size and computational resources.
- The weekly plan follows the course schedule and ensures steady progress.
- The estimated times show how long each step may take when running the analysis.
- Some steps may take longer due to errors or re-running analyses.
- Longer analyses are expected to run overnight.

## Potential Challenges

- Long runtimes for computationally intensive steps (e.g., eggNOG-mapper, Pilon)
- Possible errors during genome assembly or read mapping
- Large intermediate file sizes (e.g., BAM files) requiring significant storage
- Need to re-run steps if results are not satisfactory

## Data management plan
- Raw data will be stored in the `data/` folder  
- Processed results will be stored in `results/`  
- Scripts and commands will be stored in `code/`  
- Analysis steps will be documented in `analyses/`  
- Large sequencing files will be handled on UPPMAX and not uploaded to GitHub  
- Metadata and sample information will be stored and documented for reproducibility
