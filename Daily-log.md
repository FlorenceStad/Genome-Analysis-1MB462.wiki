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
Focused on strengthening the project structure and ensuring consistency across the Git repository and analysis directory. The directory organization was reviewed and refined to ensure a clear separation between scripts, analysis outputs, and raw input data, supporting a reproducible workflow. Also updated the .gitignore.

In parallel, the genome assembly workflow was initiated. A Flye assembly was started for the chromosome 3 Nanopore dataset as part of the long-read assembly step in the pipeline. Additionally, alignment preparation for downstream analysis was performed by preparing a BWA script for mapping Illumina reads back to the assembled genome. 
 
