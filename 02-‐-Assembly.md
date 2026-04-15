The second part of this project focused on genome assembly, polishing, and quality evaluation of the chromosome 3 dataset. The workflow included de novo assembly using long-read sequencing data, short-read mapping for error correction, and finally an evaluation of assembly quality and completeness.

# 1. Genome Assembly 
Genome assembly was performed using Flye, a de novo assembler designed for long-read sequencing data such as Nanopore. Flye was chosen as it is robust and efficient for Nanopore long-read assemblies of eukaryotic genomes. 

The assembly was generated using Nanopore reads for chromosome 3. Flye constructs contigs by building a repeat graph and resolving complex genomic regions using long-read information. The resulting assembly represents a draft genome sequence, which may still contain sequencing errors due to the error rate in Nanopore reads.

The resulting assembly statistics:
- Total length: 16,991,439 bp
- Number of Fragments (contigs): 58
- Fragments N50: 1,699,407 bp
- Largest Fragment (contig): 2,923,718 bp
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
| Total lenght (bp) | 16,991,439 | 17,023,506 |
| Largest contig (bp) | 2,923,718 | 2,929,087 |
| N50 (bp) | 1,699,407 | 1,702,741 |
| GC 8%) | 41,93 | 41,76 |

The polished assembly shows only minor changes compared to the draft assembly:
- Slight increase in total assembly length (~32 kb)
- Slight improvement in N50 (~3 kb increase)
- Small increase in largest contig size
- No change in number of contigs

These results indicate that Pilon did not alter the structural organization of the assembly, but instead refined base-level accuracy and resolved small local errors. This is expected, as polishing tools typically do not perform large-scale structural modifications.

---

# 5. BUSCO
BUSCO analysis was performed to assess genome completeness based on conserved single-copy orthologs.

BUSCO results:

- Complete:
- Single-copy:
- Duplicated:
- Fragmented:
- Missing:

[flst8788@pelle1 busco_chr3]$ cat short_summary.specific.embryophyta_odb10.busco_chr3.txt
# BUSCO version is: 5.8.2
# The lineage dataset is: embryophyta_odb10 (Creation date: 2024-01-08, number of genomes: 50, number of BUSCOs: 1614)
# Summarized benchmarking in BUSCO notation for file /home/flst8788/Genome-Analysis-1MB462/analysis/02_assembly/pilon_chr3/pilon_chr3.fasta
# BUSCO was run in mode: euk_genome_min
# Gene predictor used: miniprot

        ***** Results: *****

        C:9.4%[S:9.0%,D:0.4%],F:0.4%,M:90.1%,n:1614,E:3.9%
        152     Complete BUSCOs (C)     (of which 6 contain internal stop codons)
        145     Complete and single-copy BUSCOs (S)
        7       Complete and duplicated BUSCOs (D)
        7       Fragmented BUSCOs (F)
        1455    Missing BUSCOs (M)
        1614    Total BUSCO groups searched

Assembly Statistics:
        58      Number of scaffolds
        58      Number of contigs
        17023506        Total length
        0.000%  Percent gaps
        1 MB    Scaffold N50
        1 MB    Contigs N50


Dependencies and versions:
        hmmsearch: 3.4
        bbtools: None
        miniprot_index: 0.18-r281
        miniprot_align: 0.18-r281
        python: sys.version_info(major=3, minor=12, micro=3, releaselevel='final', serial=0)
        busco: 5.8.2
[flst8788@pelle1 busco_chr3]$

2026-04-13 22:29:58 INFO:

    -------------------------------------------------------------------------------------------
    |Results from dataset embryophyta_odb10                                                    |
    -------------------------------------------------------------------------------------------
    |C:9.4%[S:9.0%,D:0.4%],F:0.4%,M:90.1%,n:1614,E:3.9%                                        |
    |152    Complete BUSCOs (C)    (of which 6 contain internal stop codons)                   |
    |145    Complete and single-copy BUSCOs (S)                                                |
    |7    Complete and duplicated BUSCOs (D)                                                   |
    |7    Fragmented BUSCOs (F)                                                                |
    |1455    Missing BUSCOs (M)                                                                |
    |1614    Total BUSCO groups searched                                                       |
    -------------------------------------------------------------------------------------------
2026-04-13 22:29:58 INFO:       BUSCO analysis done with WARNING(s). Total running time: 743 seconds

***** Summary of warnings: *****
2026-04-13 22:17:39 WARNING:busco.busco_tools.base      Unable to remove compressed refseq file in dataset download
2026-04-13 22:29:58 WARNING:busco.busco_tools.hmmer     6 of 152 Complete matches (3.9%) contain internal stop codons in Miniprot gene predictions

2026-04-13 22:29:58 INFO:       Results written in /home/flst8788/Genome-Analysis-1MB462/analysis/02_assembly/busco_chr3/busco_chr3
2026-04-13 22:29:58 INFO:       For assistance with interpreting the results, please consult the userguide: https://busco.ezlab.org/busco_userguide.html

2026-04-13 22:29:58 INFO:       Visit this page https://gitlab.com/ezlab/busco#how-to-cite-busco to see how to cite BUSCO

These results indicate that the assembly is 