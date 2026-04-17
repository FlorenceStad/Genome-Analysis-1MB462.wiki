The third part of the project focused on structural annotation of chromosome 3. The workflow included repeat masking, RNA-seq read mapping, and gene structure prediction using BRAKER3. Both transcriptomic evidence and homologous protein data were integrated to improve gene prediction accuracy.

---

# 1. Repeat Masking
Before structural annotation, the polished genome assembly of chromosome 3 was soft-masked to reduce the risk of false gene predictions in repetitive regions. RepeatMasker was used with a plant repeat database (embryophyta), and soft-masking was applied to preserve sequence information while marking repetitive regions in lowercase.

The resulting masked genome was used as input for downstream annotation tools. Only a small fraction of the genome was masked, mainly consisting of simple repeats, which is expected when using a general repeat library rather than a species-specific de novo repeat library.

The low proportion of masked sequence suggests that most repeats in this chromosome are either species-specific or not well represented in the reference repeat database. However, soft-masking is still beneficial as it reduces the likelihood of overpredicting genes in low-complexity regions.

---

# 2. RNA-seq Processing and Mapping

gjorde RNA FastQC/MultiQC men resultaten var bra så gick direkt på mapping!

---

# 3. Structural annotation with BRAKER3
As mentioned, Braker was run directly on high-quality RNA-seq data without additional trimming, as FastQC/MultiQC indicated that preprocessing was not necessary.



