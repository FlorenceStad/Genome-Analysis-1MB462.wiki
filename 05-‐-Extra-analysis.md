### **The extra analysis questions for grade 5 are answered in the following text**

---

The final stage of the analysis focused on two extra analyses

# Gene enrichment analysis DEGs in N. japonicum.
Gene enrichment analysis was performed as an additional step to functionally interpret the differentially expressed genes (DEGs) identified in the RNA-seq analysis. The aim was to determine whether transcriptional changes observed in Chromosome 3 of N. japonicum were associated with specific biological processes or pathways. Functional annotation derived from eggNOG-mapper was used for both Gene Ontology (GO) and KEGG-based analyses.

## Gene Ontology (GO) enrichment analysis
GO enrichment analysis was performed using DEGs mapped to GO terms from the annotation dataset. Several filtering strategies were evaluated, including:

* strict filtering (padj < 0.05, |log2FC| > 1)
* relaxed filtering (padj < 0.1)
* no filtering (all expressed genes)

Despite these attempts, no significantly enriched GO terms were identified. To ensure that this result was not due to technical issues, multiple pipeline versions were tested, including different merging strategies between DEG and annotation datasets. All approaches consistently resulted in no statistically significant GO enrichment.

The lack of GO enrichment is likely due to a combination of factors, the biggest being the fact that the analysis was restricted to a single chromosome, limiting gene background size. A other factor is that the number of GO-mapped DEGs was relatively low compared to the total gene set.

## KEGG pathway enrichment analysis

KEGG-based analysis was performed using eggNOG-derived KEGG Ortholog (KO) derived from eggNOG. A gene-to-KO mapping was constructed and tested for enrichment using standard over-representation analysis (clusterProfiler). Similar to GO analysis, no statistically significant KEGG pathways were identified after multiple testing correction (clusterProfiler enrichment test, adjusted p-value < 0.05). 

This indicates that the heat stress response on Chromosome 3 is not driven by a small number of strongly enriched metabolic or signaling pathways.

## KEGG ortholog frequency analysis
KEGG pathway enrichment analysis was performed using KEGG Ortholog (KO) assignments derived from eggNOG-mapper. Gene-to-KO mappings were analyzed using over-representation analysis with clusterProfiler. No statistically significant KEGG pathway enrichment was detected after multiple testing correction (adjusted p-value < 0.05).

To further explore potential functional patterns, a descriptive frequency analysis of KEGG orthologs among DEGs was performed. This revealed recurrent annotation of several KO groups, including photosynthesis-related (LHCB-associated), oxidative stress-related (peroxidases), and signal transduction-related protein kinases.

These observations are based on annotation frequency rather than statistical enrichment and should therefore be interpreted cautiously. While they may suggest involvement of stress-related functional categories, they do not provide evidence for specific pathway-level enrichment.

Overall, both GO and KEGG enrichment analyses did not identify significantly overrepresented pathways, suggesting that the transcriptional response on Chromosome 3 is distributed across multiple functional gene families rather than concentrated in discrete metabolic pathways.

As a complementary descriptive analysis, the distribution of KEGG orthologs among differentially expressed genes was examined (Figure 1). This analysis is based on annotation frequency rather than statistical enrichment. The most frequently observed KEGG ortholog groups include photosynthesis-related proteins (LHCB-associated), oxidative stress-related enzymes such as peroxidases, and protein kinases involved in signal transduction. However, these observations should be interpreted cautiously, as they do not represent statistically significant pathway enrichment.

|KEGG Top Counts|
|------|
|<img width="300" height="250" alt="image" src="https://github.com/user-attachments/assets/00340efe-4cd5-42e0-8c77-1a4bc7d7ea2f" /> |

Figure 1. Frequency distribution of KEGG Orthologs among differentially expressed genes on Chromosome 3.

---

# Scaffold assembly with HiC data.
The second additional analysis involved structural validation of the assembly using Hi-C sequencing data. Hi-C contact frequencies reflect physical proximity between genomic regions and can be used to assess large-scale genome structure and scaffold organization. Nanopore sequencing overcomes a major limitation of short-read sequencing by producing much longer reads, which improves assembly across repetitive and structurally complex genomic regions. 

In Hi-C contact maps, incorrect joins or chromosome misassemblies are typically detected as disruptions, breaks, or off-diagonal interaction patterns instead of a continuous strong diagonal signal. Attempting to assemble scaffolds using Hi-C data alone would not produce a reliable genome assembly because Hi-C provides long-range interaction information but lacks sufficient base-level sequence information for accurate contig construction.

Hi-C reads were processed and used with the YAHS scaffolding pipeline to generate scaffold-level assemblies from polished contigs. The resulting assembly (yahs.out_scaffolds_final.fa) represents contigs ordered and oriented based on chromatin contact frequencies. Hi-C scaffolding uses the principle that genomic regions that are physically close in the nucleus will have higher contact frequencies. This allows reconstruction of chromosome-scale structures from fragmented assemblies.

A contact matrix was generated using pairtools and cooler, followed by ICE normalization to correct for technical biases. A 10 kb bin size was selected to balance resolution and signal sparsity. The balanced matrix was visualized using log-transformed contact frequencies.

The resulting Hi-C contact map shows a strong diagonal signal, indicating higher interaction frequencies between adjacent genomic regions, which is consistent with expected chromatin organization. Local interaction domains are also visible along the diagonal, suggesting structured higher-order organization.

The balanced contact matrix was visualized in Python using standard scientific libraries (NumPy, Matplotlib). A log-transformation (log1p) was applied to improve contrast and highlight biologically relevant interaction patterns. The largest contig/scaffold in the Hi-C–assisted assembly was larger than in the assembly without Hi-C data, reflecting improved long-range scaffolding and chromosome-scale organization.

|HiC Heatmap|
|------|
|<img width="300" height="250" alt="image" src="https://github.com/user-attachments/assets/4409ddb0-84b4-42a3-a832-d0a553f3a6e9" /> |

Figure 2. Hi-C contact matrix for scaffold_1 at 10 kb resolution, log-transformed and ICE-normalized.

No strong evidence of large-scale structural inconsistencies (such as extensive disruptions of the diagonal pattern) was observed. Regions with reduced signal likely reflect repetitive or low-mappability regions removed during normalization.

Overall, the Hi-C contact map supports the structural consistency of the scaffolded assembly and provides complementary validation to sequence-based assembly metrics.