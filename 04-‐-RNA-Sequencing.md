The fourth phase of the project focused on RNA-seq analysis to investigate gene expression differences between control and heat-treated samples. The workflow included read alignment to the reference genome, quantification of gene expression levels, and differential expression analysis to identify genes affected by heat stress.

The aim was to identify transcriptional responses to heat stress and relate these findings to genome annotation and the functional interpretation of genes located on Chromosome 3.

# 1. RNA-seq Processing and Mapping
RNA-seq reads from control and heat-treated samples were mapped to the repeat-masked Chromosome 3 assembly using HISAT2. Initial quality control using FastQC and MultiQC showed high-quality RNA-seq data with no major adapter contamination, and therefore no additional trimming was required.

Reads were processed into sorted BAM files using SAMtools for downstream analysis.

Mapping statistics (HISAT2 alignment)

| Sample | Overall alignment rate | 
| :--- | :--- | 
| Control_1 | 9.39% |
| Control_2 | 8.45% | 
| Control_3 | 8.54% | 
| Heat-treated_1 | 8.85% | 
| Heat-treated_2 | 8.71% | 
| Heat-treated_3 | 9.40% | 

The low alignment rate (~8–9%) reflects the fact that RNA-seq reads were mapped only to Chromosome 3 rather than a complete genome. As RNA transcripts originate from across the entire genome, most reads are expected to map outside the analyzed region. Consequently, this analysis represents a chromosome-specific expression profile rather than a whole-transcriptome analysis.

---

# 2. Gene expression quantification
Gene-level read counts were generated using featureCounts based on the BRAKER3 annotation. Only reads overlapping annotated gene regions were included in the count matrix.

Tabell

| Metric | Flye | Pilon |
| :--- | :--- | :--- |
| Number of Contigs | 58 | 58 |
| Total length (bp) | 16,991,439 | 17,023,506 |
| Largest contig (bp) | 2,923,718 | 2,929,087 |
| N50 (bp) | 1,699,407 | 1,702,741 |
| GC % | 41,93 | 41,76 |


Due to the chromosome-level scope of the reference and the low overall mapping rate, only a limited fraction (6/7%) of reads could be assigned to genes, resulting in low count depth across samples. This reduces statistical power for downstream differential expression analysis.

---

# 3. Differential expression analysis
Differential expression analysis was performed using DESeq2. After normalization and filtering of low-expression genes, statistical testing identified:

- 375 genes significantly upregulated under heat stress
- 380 genes significantly downregulated
- Total significant DEGs (padj < 0.1): ~755 genes

The number of DEGs (~755) is relatively high considering that only a single chromosome was analyzed, suggesting that Chromosome 3 contains multiple genes responsive to heat stress. The balanced number of up- and downregulated genes suggests that heat stress induces a coordinated transcriptional reprogramming rather than a unidirectional response.

This pattern is consistent with activation of stress-response pathways while simultaneously downregulating processes related to growth and normal cellular activity.

---

# 4. Functional context of differential expression (from annotation integration)

Integration with functional annotation (eggNOG results from Section 03) shows that differentially expressed genes are enriched in regulatory and stress-related functions, including:
- transcription factors (gene regulation)
- protein kinases (signal transduction)
- peroxidases (oxidative stress response)
- transport and cytoskeletal proteins (cellular reorganization)

These functional categories are consistent with a heat stress response, where cells activate protective mechanisms, regulate transcriptional programs, and adjust metabolic and structural processes.

A subset of DEGs also includes genes associated with RNA-mediated transposition, suggesting potential activation of mobile or repeat-related elements under stress conditions.

Overall, the DEGs represent a biologically coherent response to heat stress, involving both regulatory and protective pathways.

---

# 5. Quality control and visualization of expression data
To assess the quality and structure of the RNA-seq data, several standard DESeq2 visualizations were generated. 

## Heatmap

To visualize the expression patterns of the most variable genes, a heatmap was generated for the top 20 genes with the highest variance across all samples (Figure 1). The genes were selected based on their row variance, and hierarchical clustering was performed using Euclidean distance for both samples and genes.

The resulting heatmap shows a separation of the data, with samples clustering into their respective treatment groups: control and heat-treated. The hierarchical clustering correctly identifies 'Control_1', 'Control_2', 'Control_3' as one group, and the three heat-treated replicates as another. A subset of the top 20 genes, which includes g3083, g3081, g313, g1876, g1877, g1127, g285, g2376, g238, and g239, shows lower relative expression in the heat-treated samples (indicated by blue colors). The remaining genes (e.g., g2447, g274, g1439) show elevated expression under heat stress (indicated by red colors), with Control_1 potentially showing slightly higher baseline levels than other controls. This condition-specific expression pattern confirms the quality of the differential expression analysis.

|Heatmap|
|------|
|<img width="250" height="300" alt="image" src="https://github.com/user-attachments/assets/cc6bdb0f-ccbc-4fa6-9096-7dabae269f03" /> |

Figure 1. Hierarchical clustering and expression heatmap of the top 20 variable genes. 

## PCA plot

PCA of variance-stabilized expression data showed a clear separation between control and heat-treated samples along PC1, indicating that treatment condition is the main driver of variation.

One control sample showed deviation along PC2, suggesting potential technical variation or biological heterogeneity.

|PCA|
|------|
|<img width="300" height="250" alt="image" src="https://github.com/user-attachments/assets/2dffb316-5485-445f-ad07-bc21b3bce66a" /> |

Figure 2. PCA plot of variance-stabilized RNA-seq expression data showing separation of control and heat-treated samples along PC1.

## MA anc Volcano plot
MA and volcano plots confirmed the structure of differential expression:
- most genes show stable expression between conditions
- a subset shows strong positive or negative fold changes
- significant DEGs form clear up- and down-regulated groups

|MA plot|Volcano Plot|
|------|------|
|<img width="300" height="250" alt="image" src="https://github.com/user-attachments/assets/4d1ab6d3-48fb-4dac-bc44-7652ea425590" /> |<img width="300" height="250" alt="image" src="https://github.com/user-attachments/assets/12944141-b101-4e80-a94e-8553deb01e38" /> |
|3a|3b|

Figure 3a. MA plot of variance-stabilized expression data showing log2 fold change versus mean expression.
Figure 3b. Volcano plot showing statistical significance (−log10 adjusted p-value) versus log2 fold change.

Together, the MA and volcano plots indicate that heat stress induces a strong but selective transcriptional response. While most genes remain stable, a defined subset shows significant and biologically meaningful changes in expression, consistent with activation of specific stress-response pathways rather than a global shift in gene expression.






