# Biological Interpretations Summary
RNA-seq analysis of Chromosome 3 indicates a transcriptional response to heat stress, with clear separation between control and heat-treated samples and a substantial number of differentially expressed genes. Overall, the results suggest a condition-dependent change in gene expression, although the analysis is limited to a single chromosome and therefore does not represent a full genome-wide response.

Genes differentially expressed under heat stress include functions associated with stress response, regulation, and cellular maintenance. Upregulated genes include proteins involved in stress signaling and protection, while downregulated genes are more often associated with growth and general cellular metabolism.

The relatively balanced number of up- and downregulated genes suggests a mixed regulatory response involving both activation and repression of gene sets, rather than a uniform directional shift.

# Functional annotation of DEGs
Functional annotation of DEGs highlights several recurring gene categories, including transcription factors, protein kinases, peroxidases, and cytoskeletal proteins. These functions are broadly associated with gene regulation, signaling, oxidative stress response, and cellular organization.

Additionally, light-harvesting complex proteins were identified among DEGs, suggesting potential changes in photosynthesis-related processes. A small subset of genes was associated with RNA-mediated transposition, which may indicate stress-associated activation of mobile genetic elements.

Overall, these functional categories provide a descriptive overview of the gene set, but should be interpreted cautiously due to incomplete annotation coverage and limited statistical power.

# Functional enrichment and pathway analysis
GO and KEGG enrichment analyses did not identify any statistically significant pathways after multiple testing correction. This likely reflects limited statistical power due to the chromosome-level scope of the dataset and incomplete functional annotation.

A complementary frequency-based analysis of KEGG orthologs among DEGs showed repeated occurrence of genes related to photosynthesis, oxidative stress, and signaling functions. However, this represents annotation frequency rather than statistically significant enrichment.

In addition, several DEGs were associated with intracellular transport and cytoskeletal organization, including kinesin-related proteins, as well as WD40-repeat proteins involved in protein–protein interactions. These genes may indicate involvement in cellular organization-related processes during stress conditions.

Light-harvesting complex proteins were also identified among DEGs, suggesting potential adjustments in photosynthesis-related processes under heat stress.

A small subset of DEGs was associated with RNA-mediated transposition, which may indicate stress-associated activity of mobile genetic elements or genomic plasticity.

A summary table (1) of major functional categories among differentially expressed genes shows a strong enrichment of regulatory, signaling, and stress-response functions:

| Functional category | Count (DEGs) | Biological interpretation |
|--------------------|--------------|---------------------------|
| Unannotated proteins | 94 | No functional assignment (novel/divergent genes) |
| Transcription factors (e.g. Dof, zinc finger) | 10 | Gene regulation and transcriptional control |
| Protein kinases / signaling proteins (incl. LRR receptors) | 16 | Signal transduction and stress signaling |
| Peroxidases | 8 | Oxidative stress response (ROS detoxification) |
| Kinesins / motor proteins | 9 | Intracellular transport and cellular organization |
| WD40 repeat proteins | 8 | Protein–protein interactions and regulatory scaffolding |
| Light-harvesting complex proteins | 8 | Photosynthesis-related adjustment to stress |
| Transposon-related (RNA-mediated) | 6 | Potential mobile element activity / genome plasticity |

This distribution provides a descriptive overview of functional categories represented among DEGs, highlighting the presence of regulatory, stress-related, and structural proteins.

The consistency of these patterns with differential expression results and sample separation in PCA suggests a structured transcriptional response to heat stress, although functional enrichment analysis did not identify statistically significant pathways.

---

# Limitations
The analysis is limited by the focus on a single chromosome, which captures only a subset of the full genomic response. In addition, relatively low RNA-seq mapping rates (~8–9%) reduce sensitivity and may result in under-detection of expressed genes.

Functional interpretation is further constrained by the non-model status of the organism, leading to incomplete annotation coverage.

Despite these limitations, the combined results from differential expression and functional annotation suggest a structured but distributed transcriptional response to heat stress.


