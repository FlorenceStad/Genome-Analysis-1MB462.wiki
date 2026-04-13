The first part of this project is the pre-processing. Quality control and preprocessing were performed on both chromosome 3 and whole genome Illumina datasets. However, subsequent analyses primarily focused on chromosome 3 due to computational constraints.

# 1. Initial Quality Control
Quality assessment of raw sequencing data was performed using FastQC on both whole genome and chromosome 3 Illumina datasets. The purpose of this step was to evaluate the overall quality of the reads and identify potential issues prior to downstream analysis. The results are summarized in Figure 1 and 2.

The FastQC reports showed high overall sequence quality for both datasets. The per base sequence quality remained within the high-quality range (Phred score >30) across most of the read length, with a slight decrease observed towards the 3’ ends of the reads. This pattern is typical for Illumina sequencing data.

No significant adapter contamination was detected, indicating that most reads are of sufficient length and quality. The GC content distribution followed an approximately normal pattern, suggesting no major biases or contamination in the dataset.

Overall, the results indicate that the sequencing data are of high quality and suitable for downstream preprocessing and analysis.

|Whole Genome|Chromosome 3|
|------|------|
|<img width="400" height="250" alt="image" src="https://github.com/user-attachments/assets/affce24d-25ee-4ab0-b24c-04e56c2469cf" /> |<img width="400" height="250" alt="image" src="https://github.com/user-attachments/assets/7d49949d-05a9-4c92-863d-5aefe6016d6f" />|
|a) Per base sequence quality of whole genome|b) Per base sequence quality of Chromosome 3|

Figure 1. MultiQC summary of raw sequencing quality control for (a) whole genome and (b) chromosome 3 datasets. The plots show per base sequence quality for both read pairs (R1 and R2). Both datasets show consistently high sequencing quality, with only a minor decline in quality towards the 3’ ends of reads, which is expected for Illumina sequencing data.

|Whole Genome|Chromosome 3|
|------|------|
|<img width="400" height="250" alt="image" src="https://github.com/user-attachments/assets/cb9b96a8-3ed6-49bc-a6fd-1dc92ca35fc8" /> |<img width="400" height="250" alt="image" src="https://github.com/user-attachments/assets/91d5023c-e080-4477-84ed-204750068873" />|
|a) Adaptor content in whole genome|b) Adaptor content of Chromosome 3|

Figure 2. MultiQC summary of raw sequencing quality control for (a) whole genome and (b) chromosome 3 datasets. The plots show adaptor content for both read pairs (R1 and R2).

# 2. Trimming and Quality Control
Chromosome 3 pre-processing was done by first trimming the read ends using Trimmomatic. Afterwards, quality assessment using FastQC was preformed. The report indicated... which means that...

|Whole Genome|Chromosome 3|
|------|------|
|<img width="400" height="250" alt="image" src="https://github.com/user-attachments/assets/27700d1f-7bd2-4fd2-b60f-c11f96899fac" /> |<img width="400" height="250" alt="image" src="https://github.com/user-attachments/assets/27c71478-86bb-405e-8041-6b7c4afbb721" />|
|a) Per base sequence quality of whole genome after trimming|b) Per base sequence quality of Chromosome 3 after trimming|

Figure 3. MultiQC summary of post-trimming quality control for (a) whole genome and (b) chromosome 3 datasets. The plots show per base sequence quality and adapter content for both read pairs. An overall improvement in sequence quality is observed, with reduced quality drop at the 3’ ends and negligible adapter contamination.

|Whole Genome|Chromosome 3|
|------|------|
|<img width="400" height="250" alt="image" src="https://github.com/user-attachments/assets/4e731a5a-5418-49ee-b838-97031356d813" /> |<img width="400" height="250" alt="image" src="https://github.com/user-attachments/assets/2d826a1d-f6fc-488e-89ff-8ad7c51cebc4" />|
|a) Adaptor content in whole genome|b) Adaptor content of Chromosome 3|

Figure 4. MultiQC summary of post-trimming quality control for (a) whole genome and (b) chromosome 3 datasets. The plots show adaptor content for both read pairs (R1 and R2).


