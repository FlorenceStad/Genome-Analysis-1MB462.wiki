### **The extra analysis questions 19-27 are answered in the following text**

---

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

Table: RNA-seq mapping and assignment summary

Sample | Total alignments | Assigned reads | Assignment (%)
-- | -- | -- | --
Control_1 | 43.9M | 3.23M | 7.4%
Control_2 | 44.3M | 2.87M | 6.5%
Control_3 | 46.3M | 3.07M | 6.6%
Heat_1 | 45.0M | 3.02M | 6.7%
Heat_2 | 43.7M | 2.92M | 6.7%
Heat_3 | 44.9M | 3.28M | 7.3%

This summary of RNA-seq alignment and gene-level read assignment using HISAT2 and featureCounts. Assignment rates were consistently low (~6–7%), reflecting the chromosome-level scope of the reference annotation. This reduces statistical power for downstream differential expression analysis.

Statistical power could be improved by using a complete reference genome instead of a single chromosome, increasing sequencing depth, improving annotation quality, increasing the number of biological replicates, and obtaining higher RNA-seq mapping rates. Improved transcript evidence and more comprehensive functional annotation would also strengthen downstream analyses. 

---

# 3. Differential expression analysis
Differential expression analysis was performed using DESeq2. After normalization and filtering of lowly expressed genes, statistical testing identified 375 significantly upregulated and 380 significantly downregulated genes (adjusted p-value < 0.1), resulting in a total of approximately 755 differentially expressed genes. 

Differentially expressed genes were primarily sorted based on adjusted p-value and log2 fold change. Adjusted p-values were used to control for false discovery rate due to multiple testing, while fold change provided information about the magnitude and direction of expression differences. Furthermore, normalization is required to account for differences in sequencing depth and library composition between samples. DESeq2 performs internal normalization using size factors derived from the median ratio method, allowing gene expression levels to be compared across samples. 

The presence of a substantial number of DEGs suggests transcriptional differences between control and heat-treated samples. However, these results should be interpreted with caution due to the chromosome-level reference, low read assignment rates, and limited gene coverage, which may influence statistical power and detection sensitivity.

Differences between our results and those reported in the published study may result from the use of only Chromosome 3 rather than a complete genome, lower read assignment rates, incomplete annotation, and reduced transcript coverage. In addition, differences in preprocessing methods, filtering thresholds, normalization strategies, and statistical criteria may influence the number and identity of detected differentially expressed genes.

Differences in read coverage across the genome likely reflect variation in gene expression levels, with highly expressed genes showing higher coverage than weakly expressed or inactive genes. Uneven coverage may also result from differences in transcript abundance, gene length, RNA composition, or incomplete annotation of Chromosome 3. Further functional analysis (e.g. GO or pathway enrichment) would be required to assess whether these genes represent coordinated biological responses to heat stress.

---

# 4. Functional context of differential expression (from annotation integration)
Integration of differentially expressed genes with functional annotation from eggNOG-mapper provides an overview of the functional categories represented in the DE gene set.

The differentially expressed genes include proteins associated with regulatory functions such as transcription factors, signal transduction components including protein kinases, oxidative stress-related enzymes such as peroxidases, and proteins involved in transport and cytoskeletal organization.

These functions are commonly associated with cellular responses to environmental stress, including heat stress, and suggest activation of protective and regulatory mechanisms.

A subset of DEGs includes genes with similarity to transposon-related or RNA-mediated mobile elements; however, this observation should be interpreted cautiously without dedicated transposable element analysis.

Overall, the DE gene set suggests involvement of stress-responsive and regulatory pathways, although further enrichment analysis would be required to confirm functional overrepresentation.

---

# 5. Quality control and visualization of expression data
To assess the quality and structure of the RNA-seq data, several standard DESeq2 visualizations were generated. 

## Heatmap

A heatmap was generated using the top 20 differentially expressed genes across all samples to visualize global expression patterns. Hierarchical clustering was applied to both genes and samples as part of the heatmap visualization (default settings in DESeq2-based plotting functions).

The resulting heatmap (Figure 1) shows a clear separation between control and heat-treated samples, with replicates clustering according to their experimental condition. This indicates a strong condition-dependent structure in the dataset.

Several genes show consistent up- or downregulation between conditions, contributing to the observed clustering pattern and supporting the presence of a treatment-related transcriptional response.

|Heatmap|
|------|
|<img width="250" height="300" alt="image" src="https://github.com/user-attachments/assets/13d8c84d-cb1a-45e2-b77d-a0b99b2efd9d" /> |

Figure 1. Hierarchical clustering and expression heatmap of the top 20 differentially expressed genes. 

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

Together, the MA and volcano plots indicate that heat stress is associated with changes in gene expression in a subset of genes. While most genes show relatively stable expression levels, a number of genes display significant up- or downregulation between conditions. These patterns suggest a condition-dependent transcriptional response; however, further functional analysis would be required to determine the biological pathways involved.

However, the distribution of read counts per gene was highly skewed, with many genes showing low counts and a smaller subset showing very high expression levels, which is typical for RNA-seq data. Most predicted genes showed little or no detectable expression under the tested conditions. Genes with only a few counts may represent transcriptional noise; therefore, low-count genes were filtered before differential expression analysis. In practice, genes with consistently low counts across all samples are generally not considered reliably expressed.
