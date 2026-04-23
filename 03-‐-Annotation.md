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
[RNA-seq workflow](../04-%E2%80%90-RNA-Sequencing).

Briefly, paired-end reads were mapped to the repeat-masked genome using HISAT2, 
and sorted/indexed BAM files were generated with SAMtools. These alignments 
were used as input (“hints”) for BRAKER3.


To provide transcriptional evidence for gene prediction, RNA-seq reads from both control and heat-treated samples were mapped to the repeat-masked genome using HISAT2. Only preprocessed paired-end reads were used.

Initial quality control of RNA-seq data was performed using FastQC and summarized with MultiQC as seen in Figure 1. Since all samples showed high quality with no severe adapter contamination or quality issues, no additional trimming steps were required and the reads were directly used for alignment.

|MultiQC|
|------|
|<img width="400" height="250" alt="image" src="https://github.com/user-attachments/assets/84c76c84-9f31-412d-9156-c5816a4a9403" /> |

Figure 1. MultiQC summary of raw sequencing quality control for the RNA-seq data. 


HISAT2 was used to generate splice-aware alignments, and resulting alignments were sorted and indexed using SAMtools. These BAM files were later used as input evidence (“hints”) for the BRAKER3 pipeline.

Mapping statistics (HISAT2 alignment)

| Sample | Overall alignment rate | 
| :--- | :--- | 
| Control_1 | 9.39% |
| Control_2 | 8.45% | 
| Control_3 | 8.54% | 
| Heat-treated_1 | 8.85% | 
| Heat-treated_2 | 8.71% | 
| Heat-treated_3 | 9,40% | 

The overall alignment rates (~8–9%) are relatively low, which may indicate that the RNA-seq data represents a broader transcriptome than what is captured within Chromosome 3 alone, or that many reads originate from genomic regions not present or not well assembled in this chromosome.

Despite the low mapping rate, the aligned reads still provide useful splice junction evidence for BRAKER3 gene prediction when combined with protein homology information.

---

# 3. Structural annotation with BRAKER3
Structural annotation was performed using BRAKER3 within a Singularity container. BRAKER integrates GeneMark-ETP and AUGUSTUS to predict gene structures using only RNA-seq alignments. Running with homologous protein evidence was tested as well, but due to.. the Augustus could not optimize. Therefore, in the resulting analysis used for downstream analysis, only RNA-seq BAM files were provided as input. This enabled BRAKER to run in ET mode, combining transcript evidence and protein homology to improve gene prediction accuracy.

The pipeline was executed on the soft-masked genome using a custom species identifier to store AUGUSTUS training parameters. BRAKER automatically trained gene prediction models and generated genome-wide gene annotations.

Using only RNA-seq is expected to improve annotation quality compared to RNA-only approaches, especially in complex or fragmented genomic regions. The use of a related species protein dataset helps support gene predictions in regions with low transcript coverage.


---

# 4. Functional Annotation of Predicted Proteins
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

