# Gene enrichment analysis for unique and/or DEGs in N. japonicum.

Zero reuslts lol...

GO enrichment analysis was performed using DEGs mapped to GO terms from eggNOG annotation. Several approaches were tested, including:

strict DESeq2 filtering (padj < 0.05, |log2FC| > 1)
relaxed filtering (padj < 0.1)
no filtering (all expressed genes)

Despite these attempts, no significantly enriched GO terms were identified.

---

KEGG-based analysis was performed using eggNOG-derived KEGG Ortholog (KO) annotations. A gene-to-KO mapping was constructed and used to evaluate functional enrichment.

Similar to GO analysis, no statistically significant KEGG pathways were identified (clusterProfiler enrichment test, adjusted p-value < 0.05).

---

# Scaffold assembly with HiC data.

<img width="2552" height="2395" alt="min_forsta_hic" src="https://github.com/user-attachments/assets/4409ddb0-84b4-42a3-a832-d0a553f3a6e9" />

