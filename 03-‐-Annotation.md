The third part of the project focused on structural annotation of chromosome 3. The workflow included repeat masking, RNA-seq read mapping, and gene structure prediction using BRAKER3. The goal was to generate gene models supported by transcript evidence, and to assess their completeness and biological relevance.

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

The proportion of masked bases is very low (1.13%) compared to typical plant genomes, which suggests that the repeat content is likely underestimated. This is probably due to the use of a general Embryophyta repeat database, which may not capture species-specific repeats in Niphotrichum japonicum.

Despite this limitation, the soft-masked genome was used for downstream gene prediction, as low-complexity regions were still appropriately masked.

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
Structural annotation was performed using BRAKER3 within a Singularity container. BRAKER integrates GeneMark-ETP and AUGUSTUS to predict gene structures based on RNA-seq evidence. Initial attempts were made to run BRAKER with both RNA-seq and homologous protein evidence (ETP mode), but these runs failed due to issues with AUGUSTUS optimization. As a result, the final annotation was performed using RNA-seq data only (ET mode).

In this configuration, BRAKER was run using the soft-masked genome and RNA-seq BAM files as input. The pipeline automatically trained gene prediction models and generated genome-wide gene annotations.

The final BRAKER3 annotation resulted in 3,155 predicted genes and 3,833 protein sequences. The slightly higher number of proteins reflects the presence of alternative transcripts. Compared to earlier runs (~42,000 predicted genes), this result is more biologically plausible and indicates successful model training using RNA-seq evidence only (ET mode). The relatively low gene count is expected since the analysis was limited to a single chromosome and further constrained by low RNA-seq mapping rates (~8–9%), which likely reduced transcript support for gene prediction.

However, the reliance on RNA-seq data alone, combined with the low mapping rate, likely reduced sensitivity and caused many genes to be missed.

---

# 4. Assessment of annotation completeness 
To evaluate the completeness and biological quality of the predicted gene set, BUSCO was used. BUSCO assesses the presence of conserved single-copy orthologs expected in a given lineage.

The analysis was performed using the embryophyta_odb10 dataset,  which contains 1,614 conserved single-copy orthologs expected in land plants. The BRAKER3 predicted protein set was used as input.

The results were:

* Complete BUSCOs (C): 9.5%
* Single-copy (S): 6.9%
* Duplicated (D): 2.7%
* Fragmented BUSCOs (F): 0.6%
* Missing BUSCOs (M): 89.9%

The very low completeness indicates that the current BRAKER3 annotation likely underperforms in terms of recovering conserved gene content expected in plant genomes.

This is likely due to several factors:

* Low RNA-seq mapping rate (~8–9%), resulting in limited transcript support
* Use of RNA-only annotation (ET mode), without protein homology support
* Chromosome-level annotation rather than whole-genome annotation
* Potential fragmentation or incompleteness of the assembly

Overall, the annotation is incomplete and should be interpreted with caution. However, it may still be useful for exploratory analyses, particularly when focusing on expressed genes supported by RNA-seq data.

---

# 5. Functional Annotation of Predicted Proteins - (2109 annoterade protein! - få in nånstans) (eggNOG)
Functional annotation was performed using eggNOG-mapper, which assigns functional information to predicted proteins based on orthology relationships. This approach is particularly useful for non-model organisms such as _Niphotrichum japonicum_, where many genes lack direct experimental characterization. The annotation assigned functional information to approximately 55% of the predicted protein-coding genes, while the remaining genes lacked annotation, likely due to the non-model nature of the organism and limited representation in reference databases.

Protein sequences predicted by BRAKER3 were analyzed using a sensitive HMM-based search strategy to improve detection of distant homologs. The annotation output included Gene Ontology (GO) terms, KEGG pathway assignments, Pfam domains, and orthologous group classifications. 

""" Mina go termener? 
GO:0008150 (biological process)
GO:0003674 (molecular function)
GO:0005575 (cellular component)
Gene Ontology (GO) annotation showed that the predicted genes are associated with a broad range of biological processes, molecular functions, and cellular components. The predominance of general GO categories reflects the inclusion of high-level functional classifications.

det här är top-level GO terms
Det här är inte specifika funktioner, bara breda kategorier.
Tolkning: generna täcker breda biologiska funktioner (som väntat)

"""

""" kegg: / enzymklasser (kolumn 11)

Du fick mest:
“-” (1664) → ingen KEGG annotation
några enzymklasser (t.ex. 2.7.11.1)
betyder: relativt få gener kunde kopplas till specifika pathways
Tolkning: normalt för icke-modellorganism
KEGG är mer restriktivt än GO

Only a subset of genes could be assigned to specific enzymatic functions or pathways, indicating limited pathway-level annotation. This is expected for non-model organisms where many genes lack well-characterized homologs.
"""

Functional annotation revealed genes involved in transcriptional regulation, signal transduction, and stress-related processes, including transcription factors, protein kinases, and peroxidases. These functional categories are consistent with expected cellular responses to environmental stress such as heat treatment.

Functional information could be assigned to a subset of the predicted protein-coding genes, while a substantial fraction remained unannotated. This is expected given the limited representation of non-model organisms in reference databases and the evolutionary distance to well-characterized species.

The annotated genes were associated with a broad range of biological functions, including metabolism, cellular processes, and information storage. Notably, functions related to stress response and protein folding were identified, which is consistent with the transcriptional changes observed under heat stress conditions. Several differentially expressed genes were associated with these functional categories, further supporting the biological relevance of the RNA-seq results.

However, the absence of quantitative summary statistics (e.g. proportion of annotated genes) limits the ability to fully assess annotation completeness and should be included to strengthen the analysis.

Overall, the functional annotation provides a foundation for biological interpretation of predicted gene models and enables integration with differential expression results in downstream analyses.
