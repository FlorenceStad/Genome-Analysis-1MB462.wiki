FastQC också? eller? 
lite confusing med struktur nu.


---

#1. RNA-seq read alignment (HISAT2)

RNA-seq reads were aligned to the chromosome 3 reference assembly using HISAT2. This aligner was chosen due to its efficiency and suitability for spliced alignment in eukaryotic genomes, while also being lightweight in terms of computational resources.

Paired-end RNA-seq reads were mapped directly to the genome, and output was streamed to SAMtools for sorting and indexing. SAM intermediate files were not stored in order to reduce disk usage; instead, alignments were directly converted into sorted BAM format, which is required for downstream analyses such as BRAKER gene prediction.

Final outputs consist of sorted, indexed BAM files used as input for genome annotation.