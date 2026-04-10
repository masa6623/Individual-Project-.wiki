# Research Article --- RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum
### https://pubmed.ncbi.nlm.nih.gov/29162049/ 

## Project Overview
In this project, I will analyze RNA-seq data from vancomycin-resistant Enterococcus faecium. The aim of this project is to identify genes that are important for bacterial growth and survival in human serum compared to rich medium conditions. This project will help in understanding the molecular mechanisms underlying bacterial adaptation to host environments. It is based on the selected research paper and will help me understand how sequencing data can be used to study gene function and antibiotic resistance.
This project integrates genome assembly and transcriptomic analysis to study bacterial adaptation.

## Goals
- Understand the biological mechanisms of Enterococcus faecium adaptation to human serum
- Identify genes that are differentially expressed between human serum and rich medium  
- Explore how *E. faecium* adapts to host conditions  
- Relate results to antibiotic resistance  

## Research Question

- Which genes are differentially expressed in Enterococcus faecium when grown in human serum compared to rich medium, as determined by RNA-seq analysis?
- What biological pathways are involved in adaptation to host conditions?
These questions will be addressed using genome assembly and RNA-seq differential expression analysis.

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
- Canu → genome assembly using PacBio long reads
- QUAST → assembly evaluation
- BUSCO → genome completeness assessment
- MUMmerplot → genome comparison
- Prokka → genome annotation
- eggNOG-mapper → functional annotation
- BWA → read alignment
- SAMtools → processing alignment files
- HTSeq → read counting
- DESeq2 → differential expression analysis
- ResFinder  → identification of antibiotic resistance genes
- BLAST → plasmid identification and sequence comparison
- IGV → genome visualization

## Checkpoints

- After QC: Verify read quality is acceptable
- After assembly: Check N50 and contig number (QUAST)
- After BUSCO: Ensure high completeness
- After annotation: Confirm genes are predicted
- After RNA-seq: Validate count matrix
- After DESeq2: Check significant genes

## Workflow

The analysis will follow these steps:

### 1. Quality control (FastQC + MultiQC)  
   - Raw sequencing reads are first checked for quality using FastQC and summarized with MultiQC.  
   - Quality is assessed before downstream analysis.
   - Time: ~1 hour  

### 2. Genome assembly (Canu)  
   - Long-read sequencing data (PacBio/Nanopore) are assembled into a draft genome using Canu.  
   - Time: ~5 hours  

### 3. Assembly evaluation (QUAST, BUSCO, MUMmerplot)  
   - QUAST evaluates assembly statistics (e.g., N50, contig number).  
   - BUSCO assesses genome completeness.  
   - MUMmerplot compares the assembly to a reference genome.  
   - Time: ~2 hours  

### 4. Genome annotation (Prokka, eggNOG-mapper)  
   - Prokka predicts genes and generates annotation files.  
   - eggNOG-mapper assigns functional annotations and pathway information.  
   - Time: several hours  

### 5. RNA-seq analysis  
   - Genome index is built using BWA.  
   - RNA-seq reads are mapped to the genome using BWA and processed with SAMtools.  
   - HTSeq is used to count reads per gene.  
   - DESeq2 is used to identify differentially expressed genes.  
   - Time: ~10–20 hours  

### 6. Extra analysis  
   - Plasmid identification: BLAST is used to detect plasmid-related sequences.
   - Antibiotic resistance analysis: ResFinder is used to identify resistance genes.
   - Time: ~2–4 hours

### 7. Visualization  
   - Results are visualized using IGV, BLAST, and SAMtools.  
   - This step helps in interpreting genome structure, alignments, and gene expression patterns.  

### 8. Interpretation of results  
   - RNA-seq and Tn-seq results are compared to identify key genes involved in survival in human serum.  
   - Findings are related to bacterial adaptation and antibiotic resistance.  

## Flow Chart
<img width="900" height="1200" alt="image" src="https://github.com/user-attachments/assets/abab0dbb-c665-44d9-aaa4-c1e1294cbcd0" />

## Input and Output

The following table summarizes the input and output of each analysis step.

| Step              | Input                          | Output                                      |
|-------------------|--------------------------------|---------------------------------------------|
| QC                | Raw FASTQ files                | Quality reports (FastQC, MultiQC)           |
| Assembly          | Long-read sequencing data      | Draft genome assembly (.fasta)              |
| Evaluation        | Genome assembly                | Metrics (N50, BUSCO, QUAST reports)         |
| Annotation        | Genome assembly                | GFF, protein sequences                      |
| RNA-seq analysis  | RNA-seq reads + genome         | Count matrix, differential expression       |
| Extra: Resistance | Genome assembly                | Antibiotic resistance genes (ResFinder)     |
| Extra: Plasmid    | Genome assembly                | Plasmid sequences (BLAST results)           |
| Visualization     | Genome + analysis results      | Visual outputs (IGV, plots)                 |

## Time frame (Weeks)

| Week | Task |
|------|------|
| Week 1 | Read and understand paper |
|        | set up GitHub and UPPMAX  |
| Week 2 | Quality control, preprocessing and genome assembly |
| Week 3 | Assembly evaluation and genome annotation |
| Week 4 | RNA-seq alignment and differential expression analysis |
| Week 5 | Extra analysis and interpretation |
| Week 6 | Finalize results and documentation |

## Execution Plan (Estimated Runtime) 

The execution plan outlines the expected runtime and order of each analysis step.

| Step | Analysis                         | Tools                  | Estimated Time | When (Week) | Notes |
|------|----------------------------------|------------------------|----------------|-------------|-------|
| B1   | Quality Control                  | FastQC + MultiQC       | ~1h            | Week 2      | Check read quality |
| B2   | Genome Assembly                  | Canu                   | ~5–6h          | Week 2      | Long-read assembly (PacBio) |
| B3   | Assembly Evaluation              | QUAST                  | <15 min        | Week 3      | Check assembly statistics |
| B3   | Completeness Check               | BUSCO                  | ~1h            | Week 3      | Evaluate gene completeness |
| B3   | Genome Comparison (Synteny)      | MUMmerplot             | ~5–10 min      | Week 3      | Compare with reference genome |
| B4   | Annotation                       | Prokka                 | <5 min         | Week 3      | Predict genes |
| B4   | Functional Annotation            | eggNOG-mapper          | ~10–13h        | Week 3–4    | May run overnight |
| B5   | Genome Indexing                  | BWA index              | ~5 min         | Week 4      | Prepare genome for mapping |
| B5   | RNA-seq Mapping                  | BWA + SAMtools         | ~2–5h          | Week 4      | Align reads to genome |
| B5   | Read Counting                    | HTSeq                  | ~2–7h          | Week 4–5    | Generate count matrix |
| B5   | Differential Expression          | DESeq2                 | ~1h            | Week 5      | Identify DE genes |
| B6   | Antibiotic Resistance Analysis   | ResFinder   | ~1h            | Week 5      | Detect resistance genes |
| B6   | Plasmid Identification           | BLAST                  | ~1–2h          | Week 5      | Identify plasmid sequences |
| B7   | Visualization                    | IGV / BLAST            | ~1–2h          | Week 6      | Inspect results |
| Final| Interpretation & Writing         | —                      | —              | Week 6      | Relate findings to paper |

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
