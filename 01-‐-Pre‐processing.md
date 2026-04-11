The first part of this project is the pre-processing.

# 1. Initial Quality Control
Quality assessment of raw sequencing data was performed using FastQC on both whole genome and chromosome 3 Illumina datasets. The purpose of this step was to evaluate the overall quality of the reads and identify potential issues prior to downstream analysis.

The FastQC reports showed high overall sequence quality for both datasets. The per base sequence quality remained within the high-quality range (Phred score >30) across most of the read length, with a slight decrease observed towards the 3’ ends of the reads. This pattern is typical for Illumina sequencing data.

No significant adapter contamination was detected, indicating that most reads are of sufficient length and quality. The GC content distribution followed an approximately normal pattern, suggesting no major biases or contamination in the dataset.

Overall, the results indicate that the sequencing data are of high quality and suitable for downstream preprocessing and analysis.

<img width="911" height="608" alt="image" src="https://github.com/user-attachments/assets/7aecdad7-d6f7-482a-a190-0c828fa60288" />



# 2. Trimming and Quality Control
Chromosome 3 pre-processing was done by first trimming the read ends using Trimmomatic. Afterwards, quality assessment using FastQC was preformed. The report indicated... which means that...

