# Overview of the project
This repository is focused on the paper "Chromosome-level genome assembly of Niphotrichum japonicum provides new insights into heat stress responses in mosses." by Zhou X et al. (2023). The aim of this project is to re-analyze sequencing data to investigate genome structure and gene expression responses to heat stress, with a primary focus on Chromosome 3.

Although whole-genome sequencing data are available, all downstream analyses in this project are restricted to Chromosome 3 due to computational constraints and to maintain a consistent scope between genome annotation and RNA-seq analysis.

---

# Goals
The aim of the project is to 
* Assemble and evaluate the genome (or chromosome-level subset)
* Perform structural and functional gene annotation
* Identify differentially expressed genes under heat stress using RNA-seq data

These steps allow investigation of genes potentially involved in heat stress response in _Niphotrichum japonicum_.

# Data and samples
The data used in this project originates from the moss _Niphotrichum japonicum_, a species adapted to extreme environmental conditions. 

The dataset includes:
* Nanopore long-read sequencing data (for assembly)
* Illumina short reads (for polishing)
* RNA-seq Illumina paired-end data (for expression analysis)

RNA-seq samples represent control and heat-stressed conditions at multiple time points (0, 1, 3, 6, and 12 hours), enabling analysis of transcriptional changes over time.

The RNA-seq data was provided in high quality and did not require trimming, as confirmed by FastQC and MultiQC. However, the Illumina genomic reads require preprocessing.

# Workflow
The project consists of three main phases: 
1. Genome assembly and evaluation
2. Structural and functional annotation
3. RNA-seq-based expression analysis

All analyses were performed using UPPMAX HPC resources, and scripts were version-controlled using GitHub.

## Planned analyses and file types

| Step | Tool | Input files | Output files | Purpose |
|------|------|------------|-------------|--------|
| Quality control | FastQC | FASTQ | HTML reports | Assess read quality |
| Trimming | Trimmomatic | FASTQ | trimmed FASTQ | Remove low-quality bases |
| Post-QC | FastQC + MultiQC | trimmed FASTQ | QC reports | Validate trimming |
| Assembly | Flye | Nanopore FASTQ | FASTA | Draft assembly |
| Polishing | BWA + Pilon | FASTA + FASTQ | polished FASTA | Improve assembly accuracy |
| Evaluation | QUAST | FASTA | reports | Assembly statistics |
| Evaluation | BUSCO | FASTA | summary + gene sets | Gene space assessment |
| Genome masking | RepeatMasker | FASTA | masked FASTA | Remove repeats |
| Annotation | BRAKER3 | masked FASTA + RNA BAM | GTF/GFF | Gene prediction |
| Functional annotation | eggNOG-mapper | protein FASTA | annotation tables | Assign gene function |
| RNA mapping | HISAT2 | RNA FASTQ + genome | BAM | Align transcripts |
| Read counting | featureCounts | BAM + GTF | count table | Quantify expression |
| Differential expression | DESeq2 | count table | DEG tables | Identify DE genes |

## Quality control and Read preprocessing
The first step is quality control of the chromosome 3 sequencing reads using FastQC. This step is necessary to assess the overall quality of the data and identify potential issues. Following this, the Illumina genomic reads will be trimmed using Trimmomatic to remove adapters and low-quality sequences.

## Genome analysis (assembly + annotation)
The genome assembly will then be performed using long-read Nanopore data with the software Flye. This step generates contigs representing the genome sequence. Since long reads may contain errors, the assembly will be polished using Pilon together with the Illumina reads to improve accuracy. The quality of the assembled genome will then be evaluated using tools such as Quast and BUSCO, which provide metrics on completeness and correctness. Prior to structural annotation, repetitive elements in the genome will be identified and masked using RepeatMasker. This step is important to avoid incorrect gene predictions and reduce computational complexity in downstream analyses. 

## RNA-seq analysis (gene expression under heat stress)
RNA-seq reads were assessed using FastQC and summarized with MultiQC. All samples showed high quality, and no adapter contamination or severe quality issues were detected. Therefore, no trimming was performed and reads were used directly for alignment.

After obtaining an assembly, genome annotation will be carried out using BRAKER3 on the masked genome, which integrates RNA-seq data to predict gene structures, followed by functional annotation with tools such as eggNOG-mapper. This step allows for the identification of genes and their potential functions.

The RNA-seq analysis begins with mapping the transcriptome reads to the assembled genome using the HISAT2 aligner. The resulting alignments (BAM files) will then be used to count how many reads map to each gene using featureCounts. Finally, differential expression analysis will be performed using DESeq2 in R to identify genes that are significantly upregulated or downregulated in response to heat stress.

The expected outcomes of the project include a partial genome assembly, gene annotation, and the identification of genes that respond to heat stress. While the results may not fully replicate those of the original study, they should provide insights into the biological processes involved in stress adaptation in _Niphotrichum japonicum_.

# Time frame and checkpoints
The project follows the course schedule with defined checkpoints (See end of page). The first checkpoint is the project plan, followed by genome assembly in mid-April. Genome polishing and evaluation are performed shortly after, with annotation taking place towards the end of April and early May. RNA-seq analyses, including mapping, read counting, and differential expression, are carried out in May. The final stages of the project include completing the wiki and preparing for the presentation.

# Data types and storage
The project involves several types of data, including FASTQ files containing raw sequencing reads, FASTA files representing assembled genomes, BAM files from read alignments, GTF/GFF files from structural annotation, and count tables used for expression analysis. Due to the large size of sequencing data, files will be stored on UPPMAX and kept in compressed formats when possible to optimize storage usage. 

## Raw data
The raw sequencing data were organized using symbolic links pointing to the original project storage directory: /proj/uppmax2026-1-61/Genome_Analysis/2_Zhou_2023/reads/.

The following datasets were used in the project:
- Nanopore long reads: chr3_clean_nanopore.fq.gz (chromosome 3 assembly)
- Illumina paired-end reads: chr3_illumina_R1.fastq.gz, chr3_illumina_R2.fastq.gz (polishing)
- RNA-seq reads (Illumina, pre-trimmed) for expression analysis

Although whole genome sequencing data are available, the assembly and downstream analyses in this project focus primarily on chromosome 3 due to computational constraints. All analyses were performed using symbolic links without modifying the original datasets.

## Metadata
The metadata of the project will be obtained from public databases such as the NCBI Sequence Read Archive (SRA), as well as from the original paper. It will be stored in a structured format, such as a tab-separated (.tsv) file, with one sample per row and relevant variables as columns.

## Directory structure
A clear and consistent directory structure will be used to organize the project. Data, results, scripts, and metadata will be stored in separate folders to ensure that the workflow remains structured and easy to follow. Raw data will always be kept unchanged, while processed data and results will be stored separately. Scripts and documentation will be maintained in a GitHub repository to ensure version control and reproducibility.

# Schedule of checkpoints 
The project followed a structured timeline from assembly to RNA-seq analysis, with iterative debugging and pipeline refinement throughout.

- 10/4 - Project plan finished 
- 15–16/4 - Genome assembly 
- 21/4 - Polishing & evaluation 
- 24/4 - Genome masking 
- 28/4–5/5 - Annotation 
- 8/5 - RNA preprocessing 
- 11/5 - RNA mapping 
- 13/5 - Read counting 
- 19/5 - Differential expression 
- 22/5 - Wiki finalization 
- 26/5 - Presentation 

