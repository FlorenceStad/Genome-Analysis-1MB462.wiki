# Overview of the project
This repository is focused on the paper "Chromosome-level genome assembly of Niphotrichum japonicum provides new insights into heat stress responses in mosses." by Zhou X et al. (2023). During the project, sequencing data will be re-analyzed to study genome structure and gene expression under heat stress, focusing mainly on chromosome 3.

# Goals
The aim of the study is to assemble (part of) the genome of Niphotrichum japonicum. This assembly will help to identify genes and mechanisms involved in heat stress response. More specifically, the projects goals is to assemble and evaluate the genome, perform gene annotation, and identify differentially expressed genes using RNA-seq data.

# Data and samples
The data used in this project originates from the moss _Niphotrichum japonicum_, a moss known for its ability to tolerate extreme environmental conditions. The dataset includes whole genome sequencing data generated using both Nanopore long reads and Illumina short reads, as well as RNA-seq data produced with Illumina sequencing. The RNA samples were collected at different time points during heat stress exposure (0, 1, 3, 6, and 12 hours), allowing for the analysis of gene expression changes over time. The RNA-seq data has already been trimmed, while the Illumina genomic reads require preprocessing.

# Workflow
The project consists of two main parts: genome analysis and RNA-seq analysis, as well as some quality control and pre-processing. The analyses will be carried out using bioinformatics software available on UPPMAX, and GitHub will be used to store scripts, track changes, and document the workflow through the project wiki. 

## Planned analyses and file types

| Step | Tool | Input files | Output files | Purpose |
|------|------|------------|-------------|--------|
| Quality control | FastQC | FASTQ | HTML reports | Assess read quality |
| Trimming | Trimmomatic | FASTQ | trimmed FASTQ | Remove low-quality bases |
| Post-QC | FastQC + MultiQC | trimmed FASTQ | QC reports | Validate trimming |
| Assembly | Flye | Nanopore FASTQ | FASTA | Generate draft genome |
| Polishing | BWA + Pilon | FASTA + FASTQ | polished FASTA | Improve accuracy |
| Evaluation | QUAST | FASTA | reports | Assembly statistics |
| Evaluation | BUSCO | FASTA | summary + gene sets | Completeness |
| Genome masking | RepeatMasker | FASTA | masked FASTA | Mask repeats |
| Annotation | BRAKER2 | masked FASTA + RNA BAM | GTF/GFF | Gene prediction |
| Functional annotation | eggNOG-mapper | protein FASTA | annotation tables | Assign gene function |
| RNA mapping | HISAT2/STAR | RNA FASTQ + genome | BAM | Align transcripts |
| Read counting | featureCounts | BAM + GTF | count table | Quantify expression |
| Differential expression | DESeq2 | count table | DEG tables | Identify DE genes |

## Quality control and Read preprocessing
The first step is quality control of the sequencing reads using FastQC. This step is necessary to assess the overall quality of the data and identify potential issues. Following this, the Illumina genomic reads will be trimmed using Trimmomatic to remove adapters and low-quality sequences.

## Genome analysis (assembly + annotation)
The genome assembly will then be performed using long-read Nanopore data with the software Flye. This step generates contigs representing the genome sequence. Since long reads may contain errors, the assembly will be polished using Pilon together with the Illumina reads to improve accuracy. The quality of the assembled genome will then be evaluated using tools such as Quast and BUSCO, which provide metrics on completeness and correctness. Prior to structural annotation, repetitive elements in the genome will be identified and masked using RepeatMasker. This step is important to avoid incorrect gene predictions and reduce computational complexity in downstream analyses. 

## RNA-seq analysis (gene expression under heat stress)
After obtaining an assembly, genome annotation will be carried out using BRAKER2 on the masked genome, which integrates RNA-seq data to predict gene structures, followed by functional annotation with tools such as eggNOG-mapper. This step allows for the identification of genes and their potential functions.

The RNA-seq analysis begins with mapping the transcriptome reads to the assembled genome using an aligner such as HISAT2 or STAR. The resulting alignments (BAM files) will then be used to count how many reads map to each gene using featureCounts. Finally, differential expression analysis will be performed using DESeq2 in R to identify genes that are significantly upregulated or downregulated in response to heat stress.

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

