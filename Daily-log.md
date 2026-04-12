On this page, I will document the progress of the project, including both completed steps and encountered issues.

**April 6th**
I did a head start of the project and set up the overall directory structure, as outlined in _folders_strucutre.text_ (which will be continuously updated). I also started working on the project plan.  The whole-genome sequencing files were linked from the course directory to my local _data/raw_data_ directory using symbolic links to avoid duplicating large files. 

**April 8th**
Finalized the project plan. Began pre-processing by running FastQC on the raw whole-genome sequencing data. I also explored the chromosome 3 datasets for downstream analysis.

**April 9th**
I Encountered issues with insufficient time allocations for my SLURM jobs, which caused the both the FastQC and Trimmomatic pre-processing step to terminate prematurely. As a result, both these jobs had to be rerun with extended time limits and adjusted resource allocations. This highlighted the importance of estimating computational requirements more carefully.

**April 10th**
Inspected the FastQC reports for the whole-genome dataset. The results indicated generally high sequence quality, with a slight decrease in quality towards the 3' ends of the reads, which is expected for Illumina sequencing data. No major adapter contamination was observed.

Additionally, I started working on the pre-processing of the chromosome 3 dataset. FastQC was successfully run on the chromosome 3 Illumina reads, confirming similar quality patterns as observed for the whole-genome data. Then, Trimmomatic was set up and executed for both whole-genome and chromosome 3 datasets. However, as these failed over and over again, I investigated the issue using disk quota tools and identified that large output files exceeded the allowed storage. Resolved the problem by restructuring the project: moved analysis outputs (especially trimming results) to the project directory (/proj/...) and implemented symbolic links to maintain the original directory structure.

Throughout the day, improvements were also made to the GitHub repository, including adding preprocessing scripts and ensuring that only relevant code (and not large data files) is tracked using .gitignore.

**April 12th** 
As a consequence of the previous restructuring, most intermediate results had to be removed and recomputed. Updated all preprocessing scripts (FastQC and Trimmomatic) to use the project directory for input/output. Successfully reran FastQC on both raw and trimmed datasets for chromosome 3 and whole genome data. I verified that all preprocessing scripts run correctly on the new storage setup. Trimmomatic jobs for chromosome 3 and whole genome datasets are now completed without previous I/O errors. FastQC results for trimmed reads have been generated and downloaded for inspection.

Began interpreting quality control reports and planning the final structure of the preprocessing analysis, including selection of relevant plots and summarizing improvements before and after trimming.


 
