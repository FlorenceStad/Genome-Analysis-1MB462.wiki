### **The extra analysis questions 15-18 are answered in the following text**

---

The third part of the project focused on structural annotation of Chromosome 3. This included repeat masking to identify and mask repetitive regions, gene prediction to identify putative coding sequences, and functional annotation of predicted proteins to assign putative biological roles based on sequence similarity.

# 1. Repeat Masking
RepeatMasker was used to soft-mask repetitive regions in the polished assembly prior to gene prediction. This step reduces the risk of misannotating repetitive sequences as protein-coding genes.

Masking was performed using the Embryophyta repeat database with soft-masking (-xsmall), which converts repetitive regions to lowercase letters while preserving sequence information.

Results:
- Total genome size: 17,023,506 bp
- Contigs: 58 
- GC content: 41.76%
- Bases masked: 192,562 bp
- Percentage masked: 1.13%

Only a small proportion of repeats was identified using the reference database, and no major transposable element classes were detected. However, this likely reflects limitations of the repeat library rather than true absence of repeats in the genome.

The low proportion of masked bases compared to typical plant genomes suggests that repeat content may be underestimated. Despite this limitation, the soft-masked genome was used for downstream gene prediction, as low-complexity regions were appropriately masked.

---

# 2. RNA-seq Processing and Mapping
RNA-seq reads were processed and aligned as described in the 
[RNA-seq workflow](04-%E2%80%90-RNA-Sequencing).

Briefly, paired-end reads were mapped to the repeat-masked genome using HISAT2, 
and sorted/indexed BAM files were generated with SAMtools. These alignments 
were used as input (“hints”) for BRAKER3.

However, the RNA-seq mapping rate was relatively low (~8–9%), which likely limited the amount of transcript evidence available for gene prediction. This is an important limitation that affects the downstream annotation quality.

---

# 3. Structural annotation with BRAKER3
Structural annotation was performed using BRAKER3, which integrates GeneMark and AUGUSTUS for gene prediction based on genomic sequence and RNA-seq evidence.

Initial runs combining RNA-seq and protein homology (ETP mode) failed. The final annotation was therefore performed using RNA-seq-supported prediction only (ET mode).

BRAKER3 produced:
- 3,155 predicted genes
- 3,833 predicted proteins

The slightly higher number of proteins reflects the presence of alternative transcripts. The gene count is relatively low compared to full plant genomes, which is consistent with the analysis being restricted to a single chromosome and limited transcript evidence.

Overall, the resulting gene models represent a conservative but biologically plausible annotation set.

---

# 4. Assessment of annotation completeness 
BUSCO analysis was used to evaluate the completeness of the BRAKER-derived gene annotation using the embryophyta_odb10 dataset (1,614 conserved single-copy orthologs). BUSCO assesses the presence of conserved genes expected within the Embryophyta lineage.

Results:

* Complete BUSCOs (C): 9.5%
* Single-copy (S): 6.9%
* Duplicated (D): 2.7%
* Fragmented BUSCOs (F): 0.6%
* Missing BUSCOs (M): 89.9%

The low completeness likely reflects a combination of biological and technical factors. Since the dataset represents a single chromosome rather than a complete genome, many BUSCO genes are expected to be absent. In addition, the annotation was performed using RNA-only (ET) mode in BRAKER3, without protein homology support, and was limited by a low RNA-seq mapping rate (~8–9%), resulting in reduced transcript evidence for gene prediction.

Overall, the annotation is incomplete and should be interpreted with caution. However, it may still be useful for exploratory analyses of expressed genes supported by RNA-seq data.

---

# 5. Functional Annotation of Predicted Proteins

Functional annotation was performed using eggNOG-mapper, which assigns functional information to predicted proteins based on orthology relationships. This approach is particularly useful for non-model organisms such as Niphotrichum japonicum, where many genes lack direct experimental characterization.

Protein sequences predicted by BRAKER3 were analyzed using sequence similarity and orthology-based methods to identify potential functional homologs.

A total of 3,833 protein-coding genes were analyzed, of which 2,109 (~55%) were successfully assigned functional annotations using eggNOG-mapper. The remaining genes lacked annotation, likely due to limited representation in reference databases, as well as potential lineage-specific or poorly conserved sequences.

The annotation output included Gene Ontology (GO) terms, KEGG pathway assignments, Pfam domains, and orthologous group classifications.

An other proportion of predicted genes remained annotated as hypothetical proteins or lacked functional annotation altogether. This is common in non-model organisms because many genes do not have close homologs in existing reference databases, or because predicted gene models are incomplete. In addition, lineage-specific genes and rapidly evolving sequences may lack recognizable conserved domains. The problem could be addressed by improving genome completeness, increasing RNA-seq coverage, incorporating protein-homology-supported annotation methods, and using additional functional databases or experimental validation approaches.

Compared to the published reference annotation, substantially fewer genes and complete BUSCOs were detected in this project. This difference is expected because only Chromosome 3 was analyzed rather than the complete genome, and the annotation relied on limited RNA-seq support without protein-homology-assisted prediction. Consequently, the resulting annotation is more fragmented and less complete than the published annotation

## Gene Ontology (GO) annotation
GO annotation assigned predicted proteins to functional categories within the three main GO domains: biological process, molecular function, and cellular component. Many annotations corresponded to high-level or generic GO terms, indicating that a large fraction of genes could not be assigned to specific functional roles.

## KEGG pathway and enzyme annotation
Only a subset of genes could be assigned to KEGG pathways or enzyme classifications based on sequence homology. A substantial proportion of proteins (~1664) lacked KEGG pathway assignment, while a smaller fraction were associated with enzymatic functions, including kinase-related activities (EC numbers).

## Functional categories and biological relevance
Overall, functional annotation provides a broad overview of gene content and allows general classification of predicted proteins. However, pathway-level interpretation remains limited due to incomplete annotation coverage, which is common in non-model plant species.

The annotation pipeline detected several feature types, including repetitive regions, protein-coding genes, alternative transcripts, conserved protein domains, orthologs, Gene Ontology terms, and KEGG pathway assignments. Predictions supported by RNA-seq evidence and strong homology to known proteins are generally considered more reliable than unsupported ab initio predictions. Functional annotations based on conserved domains or orthology relationships are also typically more trustworthy than annotations assigned only from weak sequence similarity. Due to the relatively low RNA-seq mapping rate and lack of protein-homology-supported BRAKER prediction (ETP mode), some predicted genes may represent incomplete or inaccurate models.