# Biological Interpretations Summary
Overall, the RNA-seq analysis reveals a clear transcriptional response to heat stress, with strong separation between control and heat-treated samples and a substantial number of differentially expressed genes. This indicates that heat stress induces a broad but structured reprogramming of gene expression in Chromosome 3.

The observed transcriptional changes are consistent with a canonical heat stress response in eukaryotes, where cells activate protective mechanisms while downregulating non-essential processes to conserve energy.

Genes upregulated under heat stress are likely involved in protein folding, stress-response pathways, and maintenance of cellular homeostasis. In contrast, downregulated genes are associated with growth, general metabolism, and other energy-demanding processes that are less essential under stress conditions.

The relatively balanced number of up- and downregulated genes suggests that the response is not purely activating or repressing, but instead reflects a coordinated regulatory shift across multiple functional systems.

# Functional interpretation of annotated genes
Functional annotation of differentially expressed genes supports a coordinated transcriptional response to heat stress. DEGs are enriched in regulatory and stress-related functions, including transcription factors, protein kinases, and peroxidases, which are central to gene regulation, signaling pathways, and oxidative stress defense.

In addition, genes involved in intracellular transport and cytoskeletal organization (e.g. kinesins), as well as protein interaction scaffolding (e.g. WD40-repeat proteins), suggest broader cellular restructuring during stress adaptation. The presence of light-harvesting complex proteins indicates adjustments in photosynthesis-related processes, consistent with reduced metabolic activity under heat stress.

A subset of DEGs is associated with RNA-mediated transposition, which may indicate activation of mobile genetic elements or stress-induced genomic plasticity.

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

Together, this distribution indicates that heat stress triggers a coordinated response involving both protective and regulatory systems rather than isolated gene activity.

The consistency between differential expression patterns, functional annotation, and PCA-based sample separation supports the conclusion that heat stress induces a strong and biologically coherent transcriptional reprogramming.

# Functional enrichment and pathway-level interpretation (GO and KEGG)

GO and KEGG enrichment analyses did not identify any statistically significant terms or pathways after multiple testing correction. This is likely due to limited statistical power, driven by the chromosome-level scope and incomplete functional annotation. However, complementary KEGG ortholog frequency analysis revealed repeated representation of gene groups associated with photosynthesis (light-harvesting complexes), oxidative stress response (peroxidases), and signaling (protein kinases).

Together, these results suggest that the heat stress response is functionally structured but distributed across multiple gene families rather than concentrated in specific enriched pathways, consistent with a broad transcriptional reprogramming.

---

# Limitations
Several limitations should be considered. The analysis is restricted to Chromosome 3, which represents only a fraction of the full genome, and therefore does not capture genome-wide transcriptional responses.

In addition, RNA-seq mapping rates are relatively low (~8–9%), which reduces sensitivity and may lead to underestimation of gene expression levels and missing DEGs.

Functional annotation is also limited by the non-model nature of the organism, resulting in a substantial fraction of unannotated genes and reduced resolution in pathway-level interpretation.

Despite these limitations, the combined results from differential expression, functional annotation, and visualization methods consistently support a biologically meaningful heat stress response.
