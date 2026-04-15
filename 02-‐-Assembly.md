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

Pilon identified and corrected multiple types of errors, including:
- Single nucleotide polymorphisms (SNPs)
- Small insertions and deletions (indels)
- Local misassemblies

While most regions were successfully corrected, some local continuity breaks could not be resolved (“NoSolution”), likely due to insufficient read support or ambiguous alignments. This is however expected in complex genomic regions.

The polished assembly represents an improved version of the genome with higher base-level accuracy.

Mean frags coverage: 286
Mean total coverage: 286

---

# 4. Assembly Quality Evaluation 
QUAST was used to evaluate assembly quality metrics such as contiguity, total assembly length, and N50. Comparisons between the Flye assembly and the polished assembly allow assessment of improvements introduced by Pilon.

The QUAST analysis showed the following key metrics:

- Number of contigs:
- N50:
- Total assembly length:

[flst8788@pelle1 quast_chr3]$ cat report.txt
All statistics are based on contigs of size >= 500 bp, unless otherwise noted (e.g., "# contigs (>= 0 bp)" and "Total length (>= 0 bp)" include all contigs).

Assembly                    assembly   pilon_chr3
# contigs (>= 0 bp)         58         58
# contigs (>= 1000 bp)      57         57
# contigs (>= 5000 bp)      52         52
# contigs (>= 10000 bp)     49         50
# contigs (>= 25000 bp)     37         37
# contigs (>= 50000 bp)     26         26
Total length (>= 0 bp)      16991439   17023506
Total length (>= 1000 bp)   16990797   17022864
Total length (>= 5000 bp)   16975344   17007407
Total length (>= 10000 bp)  16950416   16992448
Total length (>= 25000 bp)  16738608   16770309
Total length (>= 50000 bp)  16371994   16403141
# contigs                   58         58
Largest contig              2923718    2929087
Total length                16991439   17023506
GC (%)                      41.93      41.76
N50                         1699407    1702741
N90                         255394     255851
auN                         1512263.8  1515186.5
L50                         4          4
L90                         15         15
# N's per 100 kbp           0.00       0.00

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