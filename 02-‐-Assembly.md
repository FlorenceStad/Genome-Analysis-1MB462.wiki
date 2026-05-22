### **The extra analysis questions 7-14 are answered in the following text**

---

The second part of this project focused on genome assembly, polishing, and quality evaluation of the Chromosome 3 dataset. The workflow included de novo assembly using long-read sequencing data, short-read alignment for error correction, and final assessment of assembly quality and completeness.

# 1. Genome Assembly 
Genome assembly was performed using Flye, a de novo assembler designed for long-read sequencing data such as Nanopore. It constructs contigs using a repeat graph approach, allowing resolution of complex genomic regions. 

No direct comparison between different assemblers was performed as only flye was used in this project. However, in general, different assemblers can produce varying results due to differences in algorithms, such as repeat graph construction, error correction strategies, and handling of long-read sequencing errors. Therefore, assemblies from different tools are not expected to be identical, even when using the same dataset.

K-mers are short DNA subsequences of length k that are used by many genome assemblers to construct de Bruijn graphs. Small k-mers improve graph connectivity and allow assembly in low-coverage regions, but they may increase ambiguity and incorrectly merge repetitive regions. Large k-mers improve specificity and help resolve repeats, but they require higher sequencing coverage and are more sensitive to sequencing errors. Therefore, k-mer size selection represents a balance between sensitivity and assembly accuracy.

The resulting assembly represents a draft genome sequence that may still contain sequencing errors due to the intrinsic error rate of Nanopore reads.

Assembly statistics:
- Total length: 16,991,439 bp
- Number of Fragments (contigs): 58
- N50: 1,699,407 bp
- Largest contig: 2,923,718 bp
- Scaffolds: 0
- Mean coverage: 576x

Overall, the assembly is relatively contiguous for a chromosome-scale dataset, with high coverage and a small number of large contigs supporting assembly confidence.

---

# 2. Read Alignment 
To improve the accuracy of the assembly, trimmed Illumina paired-end reads were mapped back to the Flye assembly using BWA. Only paired-end reads were used in this step to be able to generate reliable alignments and accurate error correction. 

Aligned reads were processed into sorted and indexed BAM files using Samtools. These alignments were used for identifying discrepancies between short reads and the long-read assembly.

Alignment statistics:
- Total reads: 39,930,928
- Mapped reads: 99.63%
- Properly paired: 98.18%
- Singletons: 0.07%
- Reads with mate mapped to different contig: ~1.1%

The very high mapping rate indicates strong agreement between Illumina reads and the assembly, supporting its base-level accuracy and suitability for polishing.

---

# 3. Assembly Polishing 
Polishing was performed using Pilon, which uses aligned Illumina reads to correct base-level errors in the draft assembly, including SNPs, small indels, and local misassemblies.

The overall assembly structure remained unchanged after polishing (same number of contigs), but minor improvements in sequence accuracy and contig lengths were observed. Some regions could not be resolved (“NoSolution”), likely due to low local read support or repetitive sequences.

**Coverage during polishing**
- Mean frags coverage: 286x
- Mean total coverage: 286x

High coverage provides strong support for error correction and increases confidence in the polished assembly.

---

# 4. Assembly Quality Evaluation 
Assembly quality was assessed using QUAST by comparing the draft Flye assembly and the polished Pilon assembly.

The QUAST analysis showed the following key metrics:

| Metric | Flye | Pilon |
| :--- | :--- | :--- |
| Number of Contigs | 58 | 58 |
| Total length (bp) | 16,991,439 | 17,023,506 |
| Largest contig (bp) | 2,923,718 | 2,929,087 |
| N50 (bp) | 1,699,407 | 1,702,741 |
| GC % | 41,93 | 41,76 |

Only minor differences were observed between the two assemblies:
- Slight increase in total assembly length (~32 kb)
- Slight improvement in N50 (~3 kb increase)
- Small increase in largest contig size
- No change in number of contigs

Ideally, a chromosome-scale assembly would contain a single contig representing the complete chromosome sequence. However, due to repetitive regions, sequencing errors, and limitations of long-read assembly, fragmented assemblies are common. In this project, 58 contigs were obtained. These results indicate that polishing primarily improved base-level accuracy rather than altering the structural organization of the assembly, which is expected for Pilon-based correction.


---

# 5. BUSCO
BUSCO was used to assess genome completeness using the embryophyta_odb10 dataset (1,614 conserved single-copy orthologs).

Results:

- Complete: 9.4%
- Single-copy: 9.0%
- Duplicated: 0.4%
- Fragmented: 0.4%
- Missing: 90.1%
- Total BUSCO groups searched: 1614

Compared to the public reference assembly, our assembly shows higher fragmentation and lower completeness, as indicated by the relatively low BUSCO scores. However, this is expected since our dataset represents only Chromosome 3 rather than a complete genome. Therefore, a direct quality comparison is not fully appropriate, but structural metrics suggest that the assembly is consistent and reliable at the chromosome level. 

---

# 6. Assembly visualization (Bandage)
To visualize the structural organization of the assembly, Bandage was used to inspect the graph structure generated during assembly. The visualization shows several large linear components, together with smaller branches and disconnected nodes, indicating a partially fragmented assembly graph.

Some of the smaller branches and disconnected regions may correspond to repetitive or low-coverage sequences, although this cannot be confirmed from the graph alone. Overall, the visualization provides a qualitative overview of the assembly structure and highlights areas of fragmentation.

|Assembly|
|------|
|<img width="300" height="250" alt="image" src="https://github.com/user-attachments/assets/a57e8713-aed9-491a-bd1d-25b230337e46" /> |

Figure 1. Bandage visualization of the genome assembly for chromosome 3. The graph illustrates contig connectivity and structural complexity in the assembly following Flye assembly and subsequent processing.