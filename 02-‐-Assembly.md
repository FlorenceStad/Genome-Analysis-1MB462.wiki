The second part of this project focused on genome assembly, polishing, and quality evaluation of the chromosome 3 dataset.

# 1. Genome Assembly 
Genome assembly was performed using Flye, a de novo assembler designed for long-read sequencing data such as Nanopore. Flye was chosen as it is robust and efficient for Nanopore long-read assemblies of eukaryotic genomes. 

The assembly was generated using Nanopore reads for chromosome 3. Flye constructs contigs by building a repeat graph and resolving complex genomic regions using long-read information. The resulting assembly represents a draft genome sequence, which may still contain sequencing errors due to the error rate in Nanopore reads.

The resulting assembly statistics:
- Total length:   16991439
- Fragments:      58
- Fragments N50:  1699407
- Largest frg:    2923718
- Scaffolds:      0
- Mean coverage:  576

---

# 2. Read Alignment 
To improve the accuracy of the assembly, trimmed Illumina paired-end reads were mapped back to the Flye assembly using BWA.

Only paired-end reads were used in this step to be able to generate reliable alignments and accurate error correction. The resulting alignments were processed into sorted and indexed BAM files using Samtools.

These alignments are later used as the basis for identifying discrepancies between the assembly and high-accuracy short reads.

[flst8788@pelle2 bwa_chr3]$ samtools flagstat aln.sorted.bam
39930928 + 0 in total (QC-passed reads + QC-failed reads)
39825420 + 0 primary
0 + 0 secondary
105508 + 0 supplementary
0 + 0 duplicates
0 + 0 primary duplicates
39782828 + 0 mapped (99.63% : N/A)
39677320 + 0 primary mapped (99.63% : N/A)
39825420 + 0 paired in sequencing
19912710 + 0 read1
19912710 + 0 read2
39101922 + 0 properly paired (98.18% : N/A)
39650872 + 0 with itself and mate mapped
26448 + 0 singletons (0.07% : N/A)
427422 + 0 with mate mapped to a different chr
358526 + 0 with mate mapped to a different chr (mapQ>=5)
[flst8788@pelle2 bwa_chr3]$

---

# 3. Assembly Polishing 
Assembly polishing was performed using Pilon, which uses aligned Illumina reads to correct sequencing errors in the draft assembly.

Pilon identified and corrected multiple types of errors, including:
- Single nucleotide polymorphisms (SNPs)
- Small insertions and deletions (indels)
- Local misassemblies

While most regions were successfully corrected, some local continuity breaks could not be resolved (“NoSolution”), likely due to insufficient read support or ambiguous alignments. This is however expected in complex genomic regions.

The polished assembly represents an improved version of the genome with higher base-level accuracy.

---

# 4. Assembly Quality Evaluation 
QUAST was used to evaluate assembly quality metrics such as contiguity, total assembly length, and N50. Comparisons between the Flye assembly and the polished assembly allow assessment of improvements introduced by Pilon.

The QUAST analysis showed the following key metrics:

- Number of contigs:
- N50:
- Total assembly length:

Comparison between the draft and polished assembly indicates:
- (improvement här)

| Metric | Flye | Pilon |
| :--- | :--- | :--- |
| Contigs | X | X |
| N50 | X | X |
| Total lenght | X | X |

---

# 5. BUSCO
BUSCO analysis was performed to assess genome completeness based on conserved single-copy orthologs.

BUSCO results:

- Complete:
- Single-copy:
- Duplicated:
- Fragmented:
- Missing:

These results indicate that the assembly is 