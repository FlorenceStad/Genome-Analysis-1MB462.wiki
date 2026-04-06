#Overview of the project
This repository is focused on the paper "Chromosome-level genome assembly of Niphotrichum japonicum provides new insights into heat stress responses in mosses." by Zhou X et al. (2023). During the project, sequencing data will be re-analyzed to study genome structure and gene expression under heat stress, focusing mainly on chromosome 3.

#Goals
The aim of the study is to assemble (part of) the genome of Niphotrichum japonicum. This assembly will help to identify genes and mechanisms involved in heat stress response. Furthermore, the gene expression changes will be analyzed using RNA-seq data to help understand genetic mechanisms of stress tolerance.

#Samples and data
Moss: Niphotrichum japonicum. Samples exposed to heat stress (0h, 1h, 3h, 6h, 12h) 

data types:
Whole Genome Sequencing: Nanopore (long reads) Illumina (short reads) 
Hi-C data (for scaffolding, not fully used here) 
RNA-seq (Illumina, already trimmed) 

FASTQ (raw reads), FASTA (genome), BAM (mapped reads), Count tables 

Larges files will be stored on UPPMAX, and compressed fromats will be used to save space. 




#Main steps of the project
##Quality control and Read preprocessing

Step: Quality control
Input: FASTQ files
Output: QC reports (HTML)
Step: Trimming
Input: raw FASTQ
Output: cleaned FASTQ

First step is to quality control and to preprocess the reads. With the purpose of assessing reads quality, and removing adapters and low-quality reads.
Software used is FastQC and Trimmomatic. The input id the raw FASTQ files, and output are the trimmed FASTQ.

QC → check read quality
Trimming → remove adapters/low-quality bases


##Genome analysis (assembly + annotation)
1. Raw reads (Nanopore + Illumina)
2. Quality control (FastQC)
3. Trim Illumina reads (Trimmomatic)
4. Assemble genome (long reads)
5. Polish assembly (short reads)
6. Hi-C scaffolding → chromosome-level genome
7. Genome annotation

Step: Assembly
Input: Nanopore reads
Output: contigs (FASTA)

The next step is to assemble the genome , correct sequencing errors as well as annotations. The annotations will help to identify genes and their functions. This will be evaluated for completeness. 
Software used is Flye, Pilon, Busco for evalutation, as well as BRAKER2 for the annotation. The inputs are the long reads which will be made contigs in fasta format. From the polising, the assembly will be used to make a improved genome.  
The annotation is the input genome+RNA data and the output is the gene predictions and functional anotations. 

This will take time, the genome assambly will take alleast 5h. The polishing will also take a long time. 12h.

Assembly → build genome sequence
Polishing → fix errors
Hi-C → organize genome into chromosomes
Annotation → identify genes/functions


##RNA-seq analysis (gene expression under heat stress)
1. RNA-seq reads (already trimmed)
2. Quality control
3. Map reads to genome
4. Count reads per gene
5. Differential expression analysis
6. Functional analysis (GO enrichment)

Step: RNA mapping
Input: RNA-seq FASTQ + genome
Output: BAM files
Step: Differential expression
Input: count matrix
Output: list of DE genes

After the genome analysis, mapping of the RNA-seq will be done. The purpose is to align reads to genome. 
Software used for mapping is HISAT2/STAR where RNA FASTQ + genome is imported to be exported as BAM files.

These gene expression BAM files will be quantified with a feauturesCounts, long time! As well as analysed with differential expression analysis to identify the gened ivloved in heat stress. With DESeq2, a lift od the DE genes will be produced. 

Mapping → align RNA reads to genome
Counting → quantify gene expression
DE analysis → find upregulated genes



#Time frame and checkpoints
10/4 - Project plan finished 
15–16/4 - Genome assembly 
21/4 - Polishing & evaluation 
24/4 - Genome masking 
28/4–5/5 - Annotation 
8/5 - RNA preprocessing 
11/5 - RNA mapping 
13/5 - Read counting 
19/5 - Differential expression 
22/5 - Wiki finalization 
26/5 - Presentation 

Day 1–2: QC + trimming
Day 3–5: Assembly
Day 6–7: Polishing + scaffolding
Day 8–9: RNA mapping
Day 10: Differential expression
Day 11+: Analysis + interpretation

Assembly = time bottleneck
Mapping large datasets = slow



#Data organisation
The directory will be structured. Rae data will be kepts unchanged, scripts will be stored on GitHub. Keeping results clearly separeted.
The metadeta will be fined in SRA in the NCVI database, paper and SraRunTable.




