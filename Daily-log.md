On this page, I will document the progress of the project, including both completed steps and encountered issues.

**April 6th**
The project structure was established according to a standard genome analysis workflow.  
This included setting up directories for raw data, analysis outputs, scripts, and logs.

Initial project planning was also started.

Whole-genome and chromosome 3 sequencing data were organized into the project’s `data/raw_data/` directory to ensure a consistent and reproducible workflow. 

---

**April 8th**
Finalized the project plan and began preprocessing of sequencing data.

- FastQC was run on raw whole-genome sequencing data to assess initial read quality.
- Chromosome 3 datasets were explored for downstream analysis.

---

**April 9th**
Encountered issues related to insufficient SLURM job time allocations, which caused preprocessing jobs (FastQC and Trimmomatic) to terminate prematurely.

Jobs were subsequently adjusted with increased runtime and rerun successfully.

This highlighted the importance of appropriate resource estimation for computational workloads.

---

**April 10th**
FastQC results for whole-genome data were inspected.

The data showed generally high sequencing quality with a mild quality drop toward the 3’ ends of reads, which is expected for Illumina sequencing.

No significant adapter contamination was detected.

Chromosome 3 preprocessing was initiated:

- FastQC was successfully run on chromosome 3 Illumina reads.
- Trimmomatic was applied to both whole-genome and chromosome 3 datasets.

All preprocessing steps were validated and organized within the project structure under `analysis/01_preprocessing/`.

---

**April 12th** 
All preprocessing workflows were successfully completed and verified.

- FastQC was run on both raw and trimmed reads (whole-genome and chromosome 3 datasets).
- Trimmomatic outputs were confirmed and integrated into the analysis pipeline.

Quality control results were reviewed to confirm improvements after trimming.

The preprocessing stage is now complete, and the project is ready for genome assembly and downstream analysis steps.

---

**April 13th**
Work focused on organizing the Git repository and refining the project directory structure to ensure consistency and a clean workflow. Also updated the .gitignore.

The Flye assembly was completed and Illumina reads were successfully aligned to the assembled genome using BWA. The resulting alignments were processed into sorted BAM files for downstream analysis.

Assembly polishing using Pilon was initiated to correct sequencing errors in the draft assembly based on the Illumina data.

--- 

**April 14th**
FastQC analysis was extended to chromosome 3 Hi-C and Nanopore reads, and output files were reorganized into dedicated subdirectories to maintain a consistent preprocessing structure.

Mostly worked on discussing and summarizing the annotation steps and results. 

---

**April 15th**
Project plan was updated based on received feedback.

Then, the genome annotation step was initiated. RepeatMasker was run on the chromosome 3 assembly to identify repetitive regions. The BRAKER3 pipeline was also started for gene prediction and is currently running as part of the annotation workflow.

---

**April 16th**
An individual meeting with the TA was held, and the workflow up to this point was approved.

RNA-seq data processing for BRAKER input was completed, including alignment of reads to the masked genome using HISAT2 and generation of sorted BAM files. FastQC and MultiQC were performed earlier and indicated high read quality, so no trimming was required before mapping.

BRAKER3 was configured and started using both RNA-seq data and a homologous protein dataset from Ceratodon purpureus. The BRAKER pipeline is currently running in ETP mode, integrating transcriptomic and protein evidence for gene prediction.

---

**April 21th**
A significant amount of time was spent troubleshooting and finalizing the BRAKER3 pipeline, including resolving issues related to gene prediction output and annotation formatting. I changed from doing a ETP analysis to a ET analysis for example and it is running through the night now. 

---

**April 22nd**
The braker3 finally gave good results. So now I'm continuing forward. However, a number of issues were encountered while setting up and running the eggNOG-mapper pipeline for functional annotation, including problems related to missing database paths and incorrect parameter settings. After several attempts and troubleshooting of module usage and command-line arguments, the decision was made to temporarily pause the eggNOG analysis in order to prioritise downstream RNA-seq processing.

So I've now instead started the featureCounts analysis for RNA-seq quantification, using the BRAKER3-generated GTF file and HISAT2-aligned BAM files. This marks the transition into gene expression analysis.

In parallel, I continued working on the project wiki, updating documentation and structuring the annotation workflow for clarity and reproducibility.

---

**April 23rd**
RNA-seq differential expression analysis was completed. The featureCounts output was processed in R, and several issues related to mismatched sample names between count data and metadata were identified and resolved. After correcting these issues, differential expression analysis was successfully performed using DESeq2.

Quality control and visualization of the results were carried out, including: Principal Component Analysis (PCA) to assess sample clustering, MA plot to visualize global expression changes, Volcano plot to highlight significantly differentially expressed genes.

Then most of my time was spent on writing on my project wiki, as well as pushing up interesting results to the git.

---

**May 5th** 
Worked on the project wiki, improving documentation and structuring previous analyses for clarity and reproducibility. Additionally, investigated possible further analyses for higher grades. 

---

**May 6th** 
Started working on extra analyses, with focus on Gene Ontology (GO) and KEGG pathway enrichment analysis. Set up initial pipelines and prepared input data derived from differential expression results.

---

**May 8th** 
Troubleshooting the GO and KEGG analysis pipelines. Despite successful execution of several steps, no significant enrichment results were obtained. Thus prompting investigation into possible causes such as input gene lists, annotation completeness, and parameter settings.

---

**May 11th** 
GO and KEGG analyses were finalized, confirming a lack of significant enrichment signals in the dataset. Based on this, the focus shifted toward structural genome analysis. Initiated Hi-C scaffolding workflow to improve assembly to chromosome-level resolution as part of higher grade objectives.

---

**May 13th** 
Significant time was spent troubleshooting the Hi-C scaffolding process, including resolving issues related to input formatting and pipeline execution. In parallel, multiple visualizations were generated to support downstream interpretation, including assembly graph visualization (Bandage), differential expression heatmaps, and exploration of gene annotation visualization approaches.

---
# Encountered Issues:
Throughout the project, multiple technical and methodological challenges were encountered. These issues affected several stages of the workflow, from preprocessing to differential expression analysis. Below is a summary of the main problems and how they were resolved. Also some potential impacts on the results. Many of the encountered issues were related to: 

* File formatting inconsistencies. 
* Software configuration challenges
* Limitations of working with partial genome data

**1. SLURM job failures due to insufficient resources**
During the preprocessing stage, several jobs (FastQC and Trimmomatic) failed prematurely due to insufficient time allocations in SLURM. This issue was resolved by increasing wall-time limits and rerunning the jobs successfully. This highlighted the importance of estimating computational requirements correctly, especially for large sequencing datasets.

**2. Low RNA-seq mapping rate (~8–9%)**
A major issue encountered during RNA-seq analysis was the low alignment rate when mapping reads with HISAT2. Only ~8–9% of reads aligned to the reference genome. This is primarily explained by the fact that the RNA-seq reads were mapped to a single chromosome (Chromosome 3) rather than a complete genome. As a result, a large fraction of reads originates from genomic regions not present in the reference.

The impact of this is that we receive a reduced statistical power in differential expression analysis, limited transcript evidence for gene prediction, and  it likely contributes to incomplete annotation (low BUSCO score).

**3. BRAKER3 instability and overprediction**
Initial attempts to run BRAKER3 using protein evidence (ETP mode) failed due to issues with AUGUSTUS optimization. As a workaround, BRAKER was run using the --skipOptimize option, which resulted in an unrealistically high number of predicted genes (~42,000), indicating severe overprediction.

This issue was resolved by switching to RNA-seq-only mode (ET), allowing BRAKER to perform proper training based on transcript evidence. The resulting gene set (~3,155 genes) was significantly smaller and more biologically plausible. A possible issue is that the final annotation is more conservative but likely incomplete.

**4. Low annotation completeness**
BUSCO analysis revealed that only ~9.5% of conserved plant genes were recovered. This is unusually low and indicates that the annotation is incomplete. Several factors likely contributed, for example the low RNA-seq mapping rate, the use of a single chromosome rather than a full genome. Also might have contributed is the lack of high-quality protein homology data and limited training data for BRAKER. 

The impact is that many genes are likely missing from the annotation and that the following functional analyses must be interpreted with this in mind.

**5. ALOT of formatting issues**
The featureCounts output contained full file paths as column names instead of simple sample identifiers. This caused mismatches with the metadata table in R during DESeq2 analysis. I also had issues with sample name mismatch in DESeq2. Even after initial fixes, sample names between countData and coldata did not match. This was due to inconsistent formatting (long file paths vs short sample names), as well as incorrect string processing attempts that removed too much information (e.g. reducing names to only “1”, “2”, “3”).

These issues highlights the required the careful debugging needed, and the importance of verifying exact string formats before transformation.

**6. eggNOG-mapper configuration issues**
During functional annotation, multiple issues were encountered with eggNOG-mapper, including: Missing database paths. Incorrect parameter settings. Module/environment conflicts


