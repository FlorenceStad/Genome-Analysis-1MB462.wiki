### **The extra analysis questions 1-6 are answered in the following text**

---

The first part of this project focused on preprocessing of sequencing data. Quality control, trimming, and post-trimming evaluation were performed on the Chromosome 3 dataset. Whole genome data was also assessed in the initial quality control step, but downstream analyses focused on Chromosome 3 due to computational constraints.

# 0. Data organization and version control
Raw sequencing data were accessed via symbolic links to the project storage directory:
/proj/uppmax2026-1-61/Genome_Analysis/2_Zhou_2023/reads/

All analyses were performed on these linked files without modifying the original data.

Version control was implemented using Git to ensure reproducibility of all scripts and documentation. A .gitignore file was used to exclude large sequencing files, intermediate outputs, and tool-generated results, keeping the repository lightweight and focused on analysis workflows.

---

# 1. Initial Quality Control
Initial quality control of raw reads was performed using FastQC and summarized with MultiQC for both whole genome and Chromosome 3 datasets (Figure 1–2).

Only paired-end reads (R1 and R2 together) were used in the downstream analyses, this as they improve the accuracy of read alignment and make genome reconstruction more reliable. Unpaired reads were excluded.

Overall, both datasets showed high sequencing quality. The per base quality scores remained consistently Phred score > 30 across most of the read length. The minor FastQC warnings observed were mainly related to the expected decline in base quality towards the 3’ ends of Illumina reads. Such warnings are common in high-throughput sequencing data and can arise from decreased sequencing accuracy in later sequencing cycles. If left uncorrected, low-quality bases may reduce mapping accuracy and negatively affect downstream analyses such as genome assembly and variant calling. 

No significant adapter contamination was detected, and GC content distributions were stable and approximately normal, suggesting minimal technical bias or contamination.

Although whole genome data was not used in later steps due to computational limitations, it was included in this step for completeness and quality comparison.

Overall, the sequencing data were considered high quality and suitable for downstream analysis.

|Whole Genome|Chromosome 3|
|------|------|
|<img width="400" height="250" alt="image" src="https://github.com/user-attachments/assets/affce24d-25ee-4ab0-b24c-04e56c2469cf" /> |<img width="400" height="250" alt="image" src="https://github.com/user-attachments/assets/7d49949d-05a9-4c92-863d-5aefe6016d6f" />|
|a) Per base sequence quality of whole genome|b) Per base sequence quality of Chromosome 3|

Figure 1. MultiQC summary of raw sequencing quality control for (a) whole genome and (b) Chromosome 3 datasets. Both show high per base sequence quality with expected decline towards read ends.

|Whole Genome|Chromosome 3|
|------|------|
|<img width="400" height="250" alt="image" src="https://github.com/user-attachments/assets/cb9b96a8-3ed6-49bc-a6fd-1dc92ca35fc8" /> |<img width="400" height="250" alt="image" src="https://github.com/user-attachments/assets/91d5023c-e080-4477-84ed-204750068873" />|
|a) Adaptor content in whole genome|b) Adaptor content of Chromosome 3|

MultiQC summary of adapter content for (a) whole genome and (b) Chromosome 3 datasets, showing negligible adapter contamination.

--- 

# 2. Trimming and Quality Control
Reads were trimmed using Trimmomatic to remove adapter sequences and low-quality bases. The quality trimming was performed using the following Trimmomatic parameters: SLIDINGWINDOW:4:20 and MINLEN:50. No separate LEADING or TRAILING trimming thresholds were applied. A sliding window of 4 bases was used to scan the reads, and trimming was triggered when the average Phred quality within the window dropped below 20. In addition, reads shorter than 50 bp after trimming were discarded. These thresholds were chosen to remove low-quality regions while retaining the majority of high-quality reads, ensuring a balance between data quality and read retention for downstream assembly and mapping.

Post-trimming quality was evaluated using FastQC to assess improvements in read quality.

The trimming statistics:
- Input read pairs: 20,979,851  
- Both reads surviving: 19,912,710 (94.91%)  
- Forward only surviving: 539,299 (2.57%)  
- Reverse only surviving: 401,084 (1.91%)  
- Dropped pairs: 126,758 (0.60%)

The high retention rate indicates that the raw data were of good quality, requiring only minimal filtering. Post-trimming analysis showed improved per-base quality and reduced quality drop at read ends, with negligible adapter contamination. 

Removing low-quality and very short reads improves the reliability of downstream analyses such as read mapping and genome assembly by reducing sequencing errors and false alignments. However, excessive trimming can reduce sequencing depth and potentially remove biologically relevant information. In this dataset, only a small fraction of reads was discarded, so the impact on coverage is expected to be minimal.

Whole genome data was not further processed after initial QC due to focus on Chromosome 3.

|R1|R2|
|------|------|
|<img width="400" height="250" alt="image" src="https://github.com/user-attachments/assets/5b1bfad6-cd67-47ed-89c0-cf766994fcd5" /> |<img width="400" height="250" alt="image" src="https://github.com/user-attachments/assets/7dbc55c4-7320-4bc7-b26f-831cae530090" />|
|a) Per base sequence quality of R1 after trimming|b) Per base sequence quality of R2 after trimming|

Figure 3. Post-trimming FastQC results for (a) R1 and (b) R2 reads, showing improved sequence quality and reduced 3’ end degradation.

|R1|R2|
|------|------|
|<img width="400" height="250" alt="image" src="https://github.com/user-attachments/assets/bb13dc5f-794a-44d8-9b51-3fae857bc4da" /> |<img width="400" height="250" alt="image" src="https://github.com/user-attachments/assets/5327be7d-a0b4-47f0-b8af-3bad2da6ad2b" />|
|a) Adaptor content in R1|b) Adaptor content of R2|

Figure 4. Adapter content in (a) R1 and (b) R2 reads after trimming, showing minimal remaining contamination.


