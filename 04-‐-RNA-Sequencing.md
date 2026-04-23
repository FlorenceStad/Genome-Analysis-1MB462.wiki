The fourth phase of the project focused on RNA-seq analysis to investigate gene expression differences between control and heat-treated samples. This included read alignment, quantification of gene expression, and differential expression analysis.

The goal was to identify genes that are significantly upregulated or downregulated under heat stress conditions, and to link these results to the structural annotation of Chromosome 3.

---

# 1. RNA-seq Processing and Mapping
To provide transcriptional evidence for gene prediction, RNA-seq reads from both control and heat-treated samples were mapped to the repeat-masked genome using HISAT2. Only preprocessed paired-end reads were used.

Initial quality control of RNA-seq data was performed using FastQC and summarized with MultiQC as seen in Figure 1. All samples showed high quality with no severe adapter contamination or quality issues. Therefore, no additional trimming steps were required and the reads were directly used for alignment.

|MultiQC|
|------|
|<img width="400" height="250" alt="image" src="https://github.com/user-attachments/assets/84c76c84-9f31-412d-9156-c5816a4a9403" /> |

Figure 1. MultiQC summary of RNA-seq quality control.

RNA-seq reads were aligned using HISAT2, a splice-aware aligner suitable for eukaryotic transcriptomes. Alignments were directly streamed to SAMtools to generate sorted and indexed BAM files, avoiding intermediate SAM files to reduce storage requirements.

Mapping statistics (HISAT2 alignment)

| Sample | Overall alignment rate | 
| :--- | :--- | 
| Control_1 | 9.39% |
| Control_2 | 8.45% | 
| Control_3 | 8.54% | 
| Heat-treated_1 | 8.85% | 
| Heat-treated_2 | 8.71% | 
| Heat-treated_3 | 9.40% | 

The overall alignment rates (~8–9%) are relatively low, which may indicate that the RNA-seq data represents a broader transcriptome than what is captured within Chromosome 3 alone, or that many reads originate from genomic regions not present or not well assembled in this chromosome.

Despite the low mapping rate, the aligned reads still provide useful splice junction evidence for BRAKER3 gene prediction when combined with protein homology information.

---

# 2. RNA-seq read alignment (HISAT2)

RNA-seq reads were aligned to the chromosome 3 reference assembly using HISAT2. This aligner was chosen due to its efficiency and suitability for spliced alignment in eukaryotic genomes, while also being lightweight in terms of computational resources.

Paired-end RNA-seq reads were mapped directly to the genome, and output was streamed to SAMtools for sorting and indexing. SAM intermediate files were not stored in order to reduce disk usage; instead, alignments were directly converted into sorted BAM format, which is required for downstream analyses such as BRAKER gene prediction.

Final outputs consist of sorted, indexed BAM files used as input for genome annotation.

---

# 3. 