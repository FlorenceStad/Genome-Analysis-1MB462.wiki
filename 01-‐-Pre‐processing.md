The first part of this project is the pre-processing. Quality control was and preprocessing as well as post-trimming quality control were performed on chromosome 3 datasets. A quality control was also done on the whole genome dataset, however, subsequent analyses primarily focused on chromosome 3 due to computational constraints.

# 0. Data organization and version control

The raw sequencing data were organized using symbolic links pointing to the original project storage directory: /proj/uppmax2026-1-61/Genome_Analysis/2_Zhou_2023/reads/

All analyses were performed using these linked files without modifying the original datasets.

Version control was implemented using Git to track all analysis scripts and project documentation.
A `.gitignore` file was used to exclude:

- Large sequencing data files
- Intermediate analysis outputs
- Tool-generated results

This ensures that the repository remains clean, lightweight, and focused on reproducible code rather than large data storage.

---

# 1. Initial Quality Control
Quality assessment of raw sequencing data was performed using FastQC on both whole genome and chromosome 3 Illumina datasets. The purpose of this step was to evaluate the overall quality of the reads and identify potential issues prior to downstream analysis. The results are summarized in Figure 1 and 2. 

Only paired-end reads (R1 and R2) were used for all analyses. Singleton/unpaired reads were excluded because downstream tools in the pipeline (including alignment and assembly-related steps) rely on properly paired reads for accurate mapping, improved alignment confidence, and reduced ambiguity in genome reconstruction.

The FastQC reports showed high overall sequence quality for both datasets. The per base sequence quality remained within the high-quality range (Phred score >30) across most of the read length, with a slight decrease observed towards the 3’ ends of the reads. This pattern is typical for Illumina sequencing data.

No significant adapter contamination was detected, and GC content distributions followed an approximately normal pattern, suggesting no major biases or contamination in either dataset.

Although whole genome data was not used further in the final analysis due to computational constraints, it was included in this initial quality assessment for completeness and to evaluate its potential for future large-scale analyses.

Overall, the results indicate that the sequencing data are of high quality and suitable for downstream analysis.


|Whole Genome|Chromosome 3|
|------|------|
|<img width="400" height="250" alt="image" src="https://github.com/user-attachments/assets/affce24d-25ee-4ab0-b24c-04e56c2469cf" /> |<img width="400" height="250" alt="image" src="https://github.com/user-attachments/assets/7d49949d-05a9-4c92-863d-5aefe6016d6f" />|
|a) Per base sequence quality of whole genome|b) Per base sequence quality of Chromosome 3|

Figure 1. MultiQC summary of raw sequencing quality control for (a) whole genome and (b) chromosome 3 datasets. The plots show per base sequence quality for both read pairs (R1 and R2 for chr3, and F1 and R2 for wg). Both datasets show consistently high sequencing quality, with only a minor decline in quality towards the 3’ ends of reads, which is expected for Illumina sequencing data.

|Whole Genome|Chromosome 3|
|------|------|
|<img width="400" height="250" alt="image" src="https://github.com/user-attachments/assets/cb9b96a8-3ed6-49bc-a6fd-1dc92ca35fc8" /> |<img width="400" height="250" alt="image" src="https://github.com/user-attachments/assets/91d5023c-e080-4477-84ed-204750068873" />|
|a) Adaptor content in whole genome|b) Adaptor content of Chromosome 3|

Figure 2. MultiQC summary of raw sequencing quality control for (a) whole genome and (b) chromosome 3 datasets. The plots show adaptor content for both read pairs (R1 and R2 for chr3, and F1 and R2 for wg).

--- 

# 2. Trimming and Quality Control
Chromosome 3 preprocessing was performed using Trimmomatic to remove adapter sequences and low-quality bases from read ends. This was followed by a second FastQC analysis to evaluate the effect of trimming.

Trimming was performed using a sliding window approach (4:20) and a minimum read length threshold of 50 bp. The process was executed using 2 CPU cores.

The trimming statistics were as follows:
- Input read pairs: 20,979,851  
- Both reads surviving: 19,912,710 (94.91%)  
- Forward only surviving: 539,299 (2.57%)  
- Reverse only surviving: 401,084 (1.91%)  
- Dropped pairs: 126,758 (0.60%)

These results indicate that the majority of reads were retained after trimming, confirming that the original dataset was of high quality and required only minimal preprocessing. The post-trimming FastQC analysis showed improved read quality, with reduced quality decline towards the 3’ ends and negligible adapter contamination.

Whole genome data was not further processed beyond the initial quality control step, as the analysis was focused on chromosome 3.

|R1|R2|
|------|------|
|<img width="400" height="250" alt="image" src="https://github.com/user-attachments/assets/5b1bfad6-cd67-47ed-89c0-cf766994fcd5" /> |<img width="400" height="250" alt="image" src="https://github.com/user-attachments/assets/7dbc55c4-7320-4bc7-b26f-831cae530090" />|
|a) Per base sequence quality of R1 after trimming|b) Per base sequence quality of R2 after trimming|

Figure 3. FastQC summary of post-trimming quality control for (a) R1 and (b) R2 paired-end reads. The plots show per base sequence quality and adapter content for both read pairs. An overall improvement in sequence quality is observed, with reduced quality drop at the 3’ ends and negligible adapter contamination.

|R1|R2|
|------|------|
|<img width="400" height="250" alt="image" src="https://github.com/user-attachments/assets/bb13dc5f-794a-44d8-9b51-3fae857bc4da" /> |<img width="400" height="250" alt="image" src="https://github.com/user-attachments/assets/5327be7d-a0b4-47f0-b8af-3bad2da6ad2b" />|
|a) Adaptor content in R1|b) Adaptor content of R2|

Figure 4. FastQC summary of post-trimming quality control for (a) R1 and (b) R2 paired-end reads. The plots show adapter content for both read pairs.


