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

The overall alignment rate (~8–9%) is very low. This is expected when mapping whole-transcriptome RNA-seq data to a single chromosome rather than a complete genome. Many reads therefore originate from regions not present in the reference assembly.

However, the low mapping rate also represents a limitation, as it reduces the amount of usable data for both gene prediction and downstream expression analysis. This likely affects sensitivity in detecting expressed genes and contributes to incomplete annotation and reduced statistical power in differential expression analysis.

The resulting BAM files were used both for BRAKER3 gene prediction and for downstream read counting.

---

# 2. Gene expression quantification

