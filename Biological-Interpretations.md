# Short summary of interpretation
Overall, the RNA-seq analysis reveals a clear transcriptional response to heat stress in the studied samples, with distinct separation between conditions and a substantial number of differentially expressed genes.

The observed transcriptional changes are consistent with a canonical heat stress response in eukaryotes, where cells activate protective mechanisms while simultaneously downregulating non-essential processes to conserve energy.

Genes strongly upregulated under heat stress are likely involved in:
* protein folding and chaperone activity
* stress response pathways
* maintenance of cellular homeostasis

Conversely, downregulated genes may be associated with:
* growth and developmental processes
* metabolic pathways not essential under stress conditions
* general transcriptional or translational activity

The relatively balanced number of up- and downregulated genes suggests a coordinated reprogramming of cellular activity rather than a simple activation or repression response.

Functional annotation further supports this interpretation by identifying genes associated with transcriptional regulation, signal transduction, and oxidative stress response, including transcription factors, protein kinases, and peroxidases. These functional categories are consistent with known cellular responses to heat stress, where signaling pathways and regulatory proteins coordinate protective mechanisms.

The presence of these annotated functions among the predicted and differentially expressed genes strengthens the biological relevance of the observed transcriptional patterns and indicates that the response is not random, but reflects activation of specific stress-response pathways.

### Table 1. Functional annotation summary of differentially expressed genes (DEGs)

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

A summary of functional categories among DEGs is provided in Table 1, highlighting the predominance of regulatory, signaling, and stress-related proteins.

---

# Limitations
Several limitations should be considered when interpreting the results:

* The analysis is restricted to Chromosome 3, representing only a fraction of the full genome. This reduces the total number of detectable genes and may bias pathway-level interpretation.
* RNA-seq mapping rates are relatively low (~8–9%), likely due to incomplete genome representation, which reduces sensitivity and may lead to underestimation of gene expression levels.
* Functional annotation is incomplete due to the non-model nature of the organism, meaning that some biologically relevant genes may lack annotation or be misclassified.

Despite these limitations, the results provide a robust indication of a heat stress response at the transcriptional level and demonstrate consistency across multiple analytical approaches (PCA, MA, volcano plots, and differential expression statistics).


