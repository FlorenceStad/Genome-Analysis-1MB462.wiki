# 1. SLURM job failures due to insufficient resources
During the preprocessing stage, several jobs (FastQC and Trimmomatic) failed prematurely due to insufficient time allocations in SLURM. This issue was resolved by increasing wall-time limits and rerunning the jobs successfully. This highlighted the importance of estimating computational requirements correctly, especially for large sequencing datasets.

# 2. Low RNA-seq mapping rate (~8–9%)
A major issue encountered during RNA-seq analysis was the low alignment rate when mapping reads with HISAT2. Only ~8–9% of reads aligned to the reference genome. This is primarily explained by the fact that the RNA-seq reads were mapped to a single chromosome (Chromosome 3) rather than a complete genome. As a result, a large fraction of reads originates from genomic regions not present in the reference.

The impact of this is that we receive a reduced statistical power in differential expression analysis, limited transcript evidence for gene prediction, and  it likely contributes to incomplete annotation (low BUSCO score).

# 3. BRAKER3 instability and overprediction
Initial attempts to run BRAKER3 using protein evidence (ETP mode) failed due to issues with AUGUSTUS optimization. As a workaround, BRAKER was run using the --skipOptimize option, which resulted in an unrealistically high number of predicted genes (~42,000), indicating severe overprediction.

This issue was resolved by switching to RNA-seq-only mode (ET), allowing BRAKER to perform proper training based on transcript evidence. The resulting gene set (~3,155 genes) was significantly smaller and more biologically plausible. A possible issue is that the final annotation is more conservative but likely incomplete.


