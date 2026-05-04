The fourth phase of the project focused on RNA-seq analysis to investigate gene expression differences between control and heat-treated samples. This included read alignment, gene quantification, and differential expression analysis.

The aim was to identify genes affected by heat stress and relate these results to both genome annotation and functional interpretation of Chromosome 3.

---

# 1. RNA-seq Processing and Mapping
RNA-seq reads from control and heat-treated samples were mapped to the repeat-masked Chromosome 3 assembly using HISAT2. Only paired-end reads were used in downstream analyses.

Initial quality control using FastQC and MultiQC showed high-quality RNA-seq data with no major adapter contamination, and therefore no additional trimming was required.

Reads were aligned using HISAT2 and processed into sorted BAM files using SAMtools for downstream analysis.

Mapping statistics (HISAT2 alignment)

| Sample | Overall alignment rate | 
| :--- | :--- | 
| Control_1 | 9.39% |
| Control_2 | 8.45% | 
| Control_3 | 8.54% | 
| Heat-treated_1 | 8.85% | 
| Heat-treated_2 | 8.71% | 
| Heat-treated_3 | 9.40% | 

The low alignment rate is expected, as RNA-seq reads were mapped only to a single chromosome rather than a full genome. This reduces the proportion of mappable reads and limits the number of genes detectable in downstream analyses.

This limitation also affects gene expression quantification and reduces sensitivity in detecting lowly expressed genes.

---

# 2. Gene expression quantification
Gene-level counts were generated using featureCounts based on the BRAKER3 annotation. Only reads overlapping annotated gene features were included.

Due to the limited genomic scope and low mapping rate, a relatively small fraction of reads could be assigned to genes, reducing overall count depth for expression analysis.

---

# 3. Differential expression analysis
Differential expression analysis was performed using DESeq2. After normalization and filtering of low-expression genes, statistical testing identified:

- 375 genes significantly upregulated under heat stress
- 380 genes significantly downregulated
- Total significant DEGs (padj < 0.1): ~755 genes

The balanced number of up- and downregulated genes suggests that heat stress induces a coordinated transcriptional reprogramming rather than a unidirectional response.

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

## PCA plot

PCA of variance-stabilized expression data showed a clear separation between control and heat-treated samples along PC1, indicating that treatment condition is the main driver of variation.

One control sample showed deviation along PC2, suggesting potential technical variation or biological heterogeneity.

|PCA|
|------|
|<img width="300" height="250" alt="image" src="https://github.com/user-attachments/assets/2dffb316-5485-445f-ad07-bc21b3bce66a" /> |

Figure 2. PCA plot of variance-stabilized RNA-seq expression data showing separation of control and heat-treated samples along PC1.

Overall, the PCA indicates that the dataset is strongly structured by treatment condition, with a clear global effect of heat stress on gene expression, while secondary sources of variation are also present and should be considered when interpreting downstream results.

## MA anc Volcano plot
The MA plot shows the relationship between mean expression and log2 fold change, confirming the presence and distribution of differentially expressed genes across a range of expression levels. The volcano plot highlights significantly differentially expressed genes based on adjusted p-values and fold change, enabling visual identification of the most strongly regulated genes.

|MA plot|Volcano Plot|
|------|------|
|<img width="300" height="250" alt="image" src="https://github.com/user-attachments/assets/4d1ab6d3-48fb-4dac-bc44-7652ea425590" /> |<img width="300" height="250" alt="image" src="https://github.com/user-attachments/assets/12944141-b101-4e80-a94e-8553deb01e38" /> |
|3a|3b|

Figure 3a. MA plot of variance-stabilized expression data showing log2 fold change versus mean expression.
Figure 3b. Volcano plot showing statistical significance (−log10 adjusted p-value) versus log2 fold change.

Visualization using MA and volcano plots further clarified the structure of differential expression as the MA plot shows that the majority of genes cluster around a log2 fold change of zero, indicating stable expression between control and heat-treated samples. These genes are predominantly non-significant and form a dense central band, representing the baseline transcriptional state. In contrast, a subset of genes deviates strongly from this centre, showing substantial positive or negative log2 fold changes and representing differentially expressed genes driving the response to heat stress.

At lower expression levels, a wider spread of log2 fold changes is observed, reflecting increased variability and reduced statistical reliability for low-count genes. In contrast, highly expressed genes display less variability and more consistent fold change estimates. Additionally, a small number of genes exhibit extreme fold changes that fall outside the plotted range and are represented as triangles, indicating particularly strong transcriptional responses.

The volcano plot reinforces these observations. Most genes form a dense cluster of non-significant points near the origin, indicating that the majority of the transcriptome is not affected by heat stress. Significantly differentially expressed genes form two distinct “arms” extending outward and upward, corresponding to upregulated and downregulated genes. The number of significant genes increases with larger effect sizes, reflecting the relationship between fold change and statistical significance.

A small subset of genes displays both very high fold changes and strong statistical support, representing the most robust candidates involved in the heat stress response. These likely correspond to key regulatory or stress-response genes.

Together, the MA and volcano plots indicate that heat stress induces a strong but selective transcriptional response. While most genes remain stable, a defined subset shows significant and biologically meaningful changes in expression, consistent with activation of specific stress-response pathways rather than a global shift in gene expression.





