
The final stage of the analysis focused on two extra analyses

# Gene enrichment analysis DEGs in N. japonicum.

Gene enrichment analysis was done as an additional functional interpretation of the differentially expressed genes (DEGs) identified in the RNA-seq analysis. The aim was to determine whether the observed transcriptional changes in N. japonicum Chromosome 3 were associated with specific biological processes or metabolic pathways. This was done using gene ontology (GO) and KEGG pathway-based approaches using functional annotations derived from eggNOG.

## Gene Ontology (GO) enrichment analysis

GO enrichment analysis was performed using DEGs mapped to GO terms from eggNOG annotation. Several approaches were tested, including:

* strict DESeq2 filtering (padj < 0.05, |log2FC| > 1)
* relaxed filtering (padj < 0.1)
* no filtering (all expressed genes)

Despite these attempts, no significantly enriched GO terms were identified. To ensure that this result was not due to technical issues, multiple pipeline versions were tested, including different merging strategies between DEG and annotation datasets. All approaches consistently resulted in no statistically significant GO enrichment.

The lack of GO enrichment is likely due to a combination of factors, the biggest being the fact that the analysis was restricted to a single chromosome, limiting gene background size. A other factor is that the number of GO-mapped DEGs was relatively low compared to the total gene set.

## KEGG pathway enrichment analysis

KEGG-based analysis was performed using eggNOG-derived KEGG Ortholog (KO) derived from eggNOG. A gene-to-KO mapping was constructed and tested for enrichment using standard over-representation analysis (clusterProfiler). Similar to GO analysis, no statistically significant KEGG pathways were identified after multiple testing correction (clusterProfiler enrichment test, adjusted p-value < 0.05). 

This indicates that the heat stress response on Chromosome 3 is not driven by a small number of strongly enriched metabolic or signaling pathways.

## KEGG ortholog frequency analysis

To further explore functional signals beyond pathway-level enrichment, a frequency-based analysis of KEGG orthologs was performed among DEGs (Figure 1).

This approach revealed that several KEGG ortholog groups were repeatedly represented among DEGs, including:

* ko:K08912
* ko:K08913
* ko:K00430
* ko:K04733
* ko:K20929

These correspond to general functional protein categories rather than discrete metabolic pathways.

|KEGG Top Counts|
|------|
|<img width="300" height="250" alt="image" src="https://github.com/user-attachments/assets/00340efe-4cd5-42e0-8c77-1a4bc7d7ea2f" /> |

Figure 1. Frequency distribution of KEGG Orthologs among differentially expressed genes on Chromosome 3.

The KEGG frequency profile suggests a broad and distributed transcriptional response to heat stress rather than pathway-specific activation. The most frequently observed functional categories indicate:

* Photosynthetic modulation: LHCB-related orthologs (ko:K08912, ko:K08913) suggest restructuring of the light-harvesting complex, consistent with reduced photodamage under heat stress.
* Oxidative stress response: Peroxidases (ko:K00430) and related enzymes indicate activation of reactive oxygen species detoxification mechanisms.
* Signal transduction: Protein kinases (ko:K04733) reflect activation of regulatory signaling pathways controlling stress-responsive gene expression.

Overall, the enrichment analyses indicate that no statistically significant GO or KEGG pathway enrichment was detected and that functional changes are instead distributed across multiple gene families. KEGG ortholog frequency analysis further reveals a biologically coherent but non-pathway-specific stress response

This suggests that heat stress induces a broad transcriptional reprogramming of Chromosome 3 rather than the activation of discrete metabolic pathways.

---

# Scaffold assembly with HiC data.

The second extra analysis performed was structural validation of the assembly using Hi-C data. Hi-C provides information about physical proximity between genomic regions in the nucleus, which can be used both for scaffolding and for evaluating the correctness of contig ordering and orientation.



The Hi-C reads were previously aligned and used together with the YAHS scaffolding pipeline to generate scaffold-level assemblies from the polished contigs. The resulting assembly (yahs.out_scaffolds_final.fa) represents contigs ordered and oriented based on chromatin interaction frequencies. Hi-C scaffolding uses the principle that genomic regions that are physically close in the nucleus will have higher contact frequencies. This allows reconstruction of chromosome-scale structures from fragmented assemblies.

## Quast & Busco failed för mina filer blev korrupta. kör inte igen... gå vidare med livet


To visualize chromatin interaction patterns, a contact matrix was generated from the Hi-C alignment data using pairtools and cooler.

The workflow included:
* Conversion of BAM alignments into paired contact format using pairtools parse
* Sorting and deduplication of read pairs using pairtools sort and pairtools dedup
* Construction of a binned contact matrix (10 kb resolution) using cooler cload pairs
* Matrix balancing using ICE (Iterative Correction and Eigenvector decomposition) normalization via cooler balance

The use of cooler was chosen due to its efficient handling of large Hi-C matrices and compatibility with downstream visualization tools. The 10 kb bin size was selected as a balance between resolution and noise, allowing clear detection of structural features without excessive sparsity.

The balanced contact matrix was visualized in Python using standard scientific libraries (NumPy, Matplotlib). A log-transformation (log1p) was applied to improve contrast and highlight biologically relevant interaction patterns.

|HiC Heatmap|
|------|
|<img width="300" height="250" alt="image" src="https://github.com/user-attachments/assets/4409ddb0-84b4-42a3-a832-d0a553f3a6e9" /> |

Figure 2. Hi-C contact matrix for scaffold_1 at 10 kb resolution, log-transformed and ICE-normalized.

The resulting heatmap shows:

A strong, continuous diagonal, indicating that adjacent genomic regions interact frequently, consistent with a correctly assembled scaffold
Clear substructures (faint square domains along the diagonal), representing local interaction domains within the chromosome
White horizontal and vertical lines, corresponding to regions with low or filtered signal (e.g. repetitive regions, centromeres, telomeres, or gaps)
4. Interpretation and validation

The presence of a strong diagonal signal confirms that contigs have been correctly ordered and oriented during scaffolding. In a correctly assembled genome, interaction frequency decreases smoothly with genomic distance, which is reflected in the continuous diagonal pattern.

The absence of major off-diagonal artifacts suggests that large-scale misassemblies (such as inversions or translocations) are unlikely.

The filtered regions (white lines) are expected and result from normalization steps that remove bins with insufficient or biased signal to avoid introducing systematic errors.

Overall, the Hi-C contact map supports the structural integrity of the scaffolded assembly and provides an additional level of validation beyond sequence-based metrics.


