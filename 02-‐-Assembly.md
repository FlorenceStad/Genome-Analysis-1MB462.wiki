The second part of this project focused on genome assembly, polishing, and quality evaluation of the chromosome 3 dataset. The workflow included de novo assembly using long-read sequencing data, short-read mapping for error correction, and finally an evaluation of assembly quality and completeness.

# 1. Genome Assembly 
Genome assembly was performed using Flye, a de novo assembler designed for long-read sequencing data such as Nanopore. Flye was chosen as it is robust and efficient for Nanopore long-read assemblies of eukaryotic genomes. 

The assembly was generated using Nanopore reads for chromosome 3. Flye constructs contigs by building a repeat graph and resolving complex genomic regions using long-read information. The resulting assembly represents a draft genome sequence, which may still contain sequencing errors due to the error rate in Nanopore reads.

The resulting assembly statistics:
- Total length: 16,991,439 bp
- Number of Fragments (contigs): 58
- N50: 1,699,407 bp
- Largest contig: 2,923,718 bp
- Scaffolds: 0
- Mean coverage: 576x

These results indicate that the assembly is relatively contiguous for a chromosome-scale dataset, with a small number of large contigs and high sequencing coverage supporting assembly confidence.

---

# 2. Read Alignment 
To improve the accuracy of the assembly, trimmed Illumina paired-end reads were mapped back to the Flye assembly using BWA. Only paired-end reads were used in this step to be able to generate reliable alignments and accurate error correction. 

The resulting alignments were processed into sorted and indexed BAM files using Samtools. These alignments are later used as the basis for identifying discrepancies between the high-accuracy short reads and the long-read assembly.

Alignment statistics (BWA/samtools flagstat):
- Total reads: 39,930,928
- Mapped reads: 99.63%
- Properly paired: 98.18%
- Singletons: 0.07%
- Reads with mate mapped to different contig: ~1.1%

These results indicate a very high mapping rate, suggesting strong agreement between the Illumina reads and the assembled genome. This supports the correctness of the assembly at the base level and provides a strong foundation for polishing.

---

# 3. Assembly Polishing 
Assembly polishing was performed using Pilon, which uses aligned Illumina reads to correct sequencing errors in the draft assembly.

Pilon primarily improves base-level accuracy by correcting:
- Single nucleotide polymorphisms (SNPs)
- Small insertions and deletions (indels)
- Local misassemblies

The polished assembly retained the same overall structure (same number of contigs), but showed improved sequence accuracy and minor adjustments in contig lengths. Some local regions could not be resolved by Pilon (“NoSolution”), likely due to insufficient read support or repetitive genomic structure. This is expected in complex genomic regions and does not necessarily indicate errors in the assembly pipeline.

**Coverage during polishing**
- Mean frags coverage: 286x
- Mean total coverage: 286x

The high coverage indicates strong short-read support for polishing, which increases confidence in the corrected assembly.

---

# 4. Assembly Quality Evaluation 
Assembly quality was evaluated using QUAST by comparing the draft Flye assembly and the polished Pilon assembly. This allows assessment of whether polishing improves structural or contiguity-based metrics.

The QUAST analysis showed the following key metrics:

| Metric | Flye | Pilon |
| :--- | :--- | :--- |
| Number of Contigs | 58 | 58 |
| Total length (bp) | 16,991,439 | 17,023,506 |
| Largest contig (bp) | 2,923,718 | 2,929,087 |
| N50 (bp) | 1,699,407 | 1,702,741 |
| GC 8% | 41,93 | 41,76 |

The polished assembly shows only minor changes compared to the draft assembly:
- Slight increase in total assembly length (~32 kb)
- Slight improvement in N50 (~3 kb increase)
- Small increase in largest contig size
- No change in number of contigs

These results indicate that Pilon did not alter the structural organization of the assembly, but instead refined base-level accuracy and resolved small local errors. This is expected, as polishing tools typically do not perform large-scale structural modifications.

---

# 5. BUSCO
BUSCO analysis was performed to assess genome completeness based on conserved single-copy orthologs (embryophyta_odb10 dataset).

BUSCO results:

- Complete: 9.4%
- Single-copy: 9.0%
- Duplicated: 0.4%
- Fragmented: 0.4%
- Missing: 90.1%
- Total BUSCO groups searched: 1614

The low BUSCO completeness is not unexpected, as this dataset represents only chromosome 3 rather than a complete genome. BUSCO is designed to evaluate genome completeness across whole genomes, and therefore a large proportion of conserved genes are absent simply because they are located on other chromosomes.

The presence of complete BUSCOs indicates that gene-containing regions are correctly assembled, despite the dataset representing only a partial genome. While the high proportion of missing BUSCOs reflects the partial nature of the dataset rather than poor assembly quality.
