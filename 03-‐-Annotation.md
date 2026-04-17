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
To provide transcriptional evidence for gene prediction, RNA-seq reads from both control and heat-treated samples were mapped to the repeat-masked genome using HISAT2. Only preprocessed paired-end reads were used.

Initial quality control of RNA-seq data was performed using FastQC and summarized with MultiQC. Since all samples showed high quality (no severe adapter contamination or quality issues), no additional trimming steps were required and the reads were directly used for alignment.

HISAT2 was used to generate splice-aware alignments, and resulting alignments were sorted and indexed using SAMtools. These BAM files were later used as input evidence (“hints”) for the BRAKER3 pipeline.

Mapping statistics (HISAT2 alignment)

Sample	Overall alignment rate
Control_1	9.39%
Control_2	8.45%
Control_3	8.54%
Heat-treated_1	8.85%
Heat-treated_2	8.71%
Heat-treated_3	9.40%
Interpretation

The overall alignment rates (~8–9%) are relatively low, which may indicate one or more of the following:

RNA-seq reads originate from a broader transcriptome not fully represented in Chromosome 3 alone
Incomplete or fragmented genome representation for expressed genes
Strict mapping parameters or high genomic divergence
A large fraction of reads originating from regions outside this chromosome

Despite the low mapping rate, the aligned reads still provide sufficient splice junction evidence for BRAKER3, which integrates both RNA-seq and protein homology information for improved gene prediction robustness.



---

# 3. Structural annotation with BRAKER3
As mentioned, Braker was run directly on high-quality RNA-seq data without additional trimming, as FastQC/MultiQC indicated that preprocessing was not necessary.



