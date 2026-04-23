The third part of the project focused on structural annotation of chromosome 3. The workflow included repeat masking, RNA-seq read mapping, and gene structure prediction using BRAKER3. Both transcriptomic evidence and homologous protein data were integrated to improve gene prediction accuracy.

---

# 1. Repeat Masking
RepeatMasker was used to identify and soft-mask repetitive regions in the polished Chromosome 3 assembly prior to gene prediction. Masking is an important preprocessing step because repetitive sequences can otherwise be misidentified as protein-coding genes, leading to inflated gene counts and incorrect gene structures.

The masking was performed using the Embryophyta repeat database and soft-masking (-xsmall), which converts repetitive regions to lowercase letters while preserving sequence information.

The RepeatMasker output showed:
- Total genome size: 17,023,506 bp
- Number of sequences: 58 contigs
- GC content: 41.76%
- Bases masked: 192,562 bp
- Percentage masked: 1.13%

All identified repeats belonged to simple repeats, while no interspersed transposable elements (LINEs, SINEs, LTRs, DNA transposons) were detected.

The resulting masked genome was used as input for downstream annotation tools. As seen above, only a small fraction of the genome was masked (1.13%), suggests that Chromosome 3 contains relatively few detectable repetitive elements based on the reference database used. The absence of annotated transposable elements likely reflects either a true low repeat content in this chromosome or, more likely, limitations of using a generalized plant repeat database that may not capture species-specific repeats in Niphotrichum japonicum.

Despite this limitation, soft-masking successfully removed low-complexity and simple repeat regions, making the genome suitable for downstream gene prediction in BRAKER3.

---

# 2. RNA-seq Processing and Mapping
RNA-seq reads were processed and aligned as described in the 
[RNA-seq workflow](04-%E2%80%90-RNA-Sequencing).

Briefly, paired-end reads were mapped to the repeat-masked genome using HISAT2, 
and sorted/indexed BAM files were generated with SAMtools. These alignments 
were used as input (“hints”) for BRAKER3.

---

# 3. Structural annotation with BRAKER3
Structural annotation was performed using BRAKER3 within a Singularity container. BRAKER integrates GeneMark-ETP and AUGUSTUS to predict gene structures using only RNA-seq alignments. Running with homologous protein evidence was tested as well, but due to.. the Augustus could not optimize. Therefore, in the resulting analysis used for downstream analysis, only RNA-seq BAM files were provided as input. This enabled BRAKER to run in ET mode, combining transcript evidence and protein homology to improve gene prediction accuracy. This is especially important in fragmented chromosome-level assemblies where RNA coverage may be uneven.

The pipeline was executed on the soft-masked genome using a custom species identifier to store AUGUSTUS training parameters. BRAKER automatically trained gene prediction models and generated genome-wide gene annotations.

Due to low RNA-seq mapping rates (~8–9%) and limited protein homology support, BRAKER was run in an RNA-only (ET) mode to assess the stability of gene predictions without external protein constraints. This approach resulted in a more conservative gene set (~3,155 genes), which is substantially lower and biologically more plausible compared to the previous skipOptimize run (~42,000 genes), suggesting that the earlier run likely suffered from overprediction due to insufficient training convergence and lack of optimization.

Using only RNA-seq is expected to improve annotation quality compared to RNA-only approaches, especially in complex or fragmented genomic regions. The use of a related species protein dataset helps support gene predictions in regions with low transcript coverage.

---

# 4. Assessment of annotation completeness 
To evaluate the completeness and biological quality of the predicted gene set, BUSCO was used. BUSCO assesses the presence of evolutionarily conserved single-copy orthologs and provides a quantitative measure of annotation completeness.

The analysis was performed using the embryophyta_odb10 dataset,  which contains 1,614 conserved single-copy orthologs expected in land plants, and is thus appropriate for land plant genomes. The BRAKER3 predicted protein set was used as input.

The results showed that only 9.5% of BUSCO genes were completely recovered in the annotation, with 6.9% present as single-copy genes and 2.7% as duplicated genes. In addition, 0.6% of BUSCOs were fragmented, while the majority (89.9%) were missing.

Complete BUSCOs (C): 9,5%
Single-copy (S): 6,9%
Duplicated (D): 2,7%
Fragmented BUSCOs (F): 0,6%
Missing BUSCOs (M): 89,9%

Overall, the low completeness indicates that the current BRAKER3 annotation likely underperforms in terms of recovering conserved gene content expected in plant genomes.

The high proportion of missing BUSCO genes suggests that many conserved genes are either not predicted or not correctly assembled within the annotated gene set. Several factors may contribute to this result, for example the low RNA-seq mapping rate (~8–9%). This likely resulted in limited transcript evidence for gene model training, reducing sensitivity of gene prediction. Also the fact that is was a chromosome-level annotation (single chromosome only), and no closely related high-quality protein annotation was available.

Despite integrating RNA-seq evidence, the BRAKER3 ET-mode annotation shows low BUSCO completeness, indicating that the gene set is likely incomplete and should be interpreted cautiously for downstream functional analyses. However, it may still be useful for exploratory analyses and expression-based studies, particularly when combined with filtering for high-confidence gene models.

---

# 5. Functional Annotation of Predicted Proteins
Functional annotation was performed using eggNOG-mapper, which assigns functional information to predicted protein sequences based on precomputed orthologous groups from the eggNOG database. This step complements structural annotation by providing biological interpretation of predicted genes.

Protein sequences predicted by BRAKER3 were analyzed using eggNOG-mapper in protein mode. The analysis was performed using a sensitive HMM-based search strategy to improve detection of distant homologs. Functional annotation included Gene Ontology (GO) terms, KEGG pathway mapping, and protein domain identification (Pfam).

Because Niphotrichum japonicum is a non-model organism, many predicted genes lack direct functional annotation. eggNOG-mapper enables transfer of functional information from evolutionarily related proteins, allowing biological interpretation of gene models.

The analysis produced functional annotation tables including:
GO terms (biological process, molecular function, cellular component)
KEGG pathway assignments
Protein domain annotations (Pfam)
Orthologous group classifications
Interpretation

This functional annotation enables downstream biological interpretation of gene predictions, particularly in relation to stress response mechanisms. Combined with differential expression analysis, it allows identification of candidate genes involved in heat stress adaptation.

