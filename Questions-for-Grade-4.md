### Reads Quality Control

- **What is the structure of a FASTQ file? How is the quality of the data stored in the FASTQ files and how are paired reads identified?**

A FASTQ file is a type of text file that stores each sequencing entry using four lines: 

**Line 1**: starts with @ and contains a sequence identifier 

**Line 2**: contains the sequence (A, T, C, G, and N) 

**Line 3**: contains a separator + 

**Line 4**: contains the quality scores for each base in the sequence 

The quality of each base is stored in line 4 using ASCII characters. Each character corresponds to a Phred quality score, calculated as Q = -10 log₁₀(e), where *e* is the estimated probability of a base being wrong. Higher scores mean better quality and higher confidence in the base call.

In paired-end sequencing, reads are saved in two separate FASTQ files — one for each end of the DNA fragment. There are two main ways to identify which reads form a pair: 

1. File-based naming: paired reads are stored in separate files, like `sample_R1.fastq` and `sample_R2.fastq`, with matching read names

2. Read ID pattern: the read descriptor includes a `ReadNum` field that indicates whether it's read 1 or read 2, like `@... 1:N:0:13` for read 1 and `@... 2:N:0:13` for read 2

- **What is read preprocessing?**
  
Read preprocessing refers to the steps taken to clean and prepare raw sequencing reads before they are used in downstream analyses. This process usually involves checking the quality of the reads, trimming low-quality bases or adapter sequences, removing very short reads, and filtering out possible contaminants. The goal is to improve the overall quality of the dataset and reduce the chance of errors in the later stages of the analysis.

- **What parameters are of interest when looking into read quality?**

When checking read quality, we usually look at parameters like per base sequence quality, which shows how accurate each base call is, and per sequence quality scores, which summarize read-level quality. Other important ones include GC content, adapter content, and the number of N bases, which indicate uncertainty in base calling.

### Genome and Metagenome Assembly

- **What does it mean to assemble genomic reads and what should the output be?**

Genome assembly refers to the process of reconstructing the original genomic sequence by combining short sequencing reads into longer, continuous stretches of DNA. The result is a collection of contigs (contiguous sequences), and in some cases, scaffolds, which are groups of contigs ordered and oriented. The final output aims to represent the genome as accurately and completely as possible.

- **What information can you get from the plots and reports given by the assembler (if you get any)?**

Assembler reports and plots provide useful information about the quality and completeness of the genome assembly. These typically include assembly statistics, such as the total number of contigs, their length distribution, N50 value, and total assembly size. In addition, they often include read coverage information, showing how well the reads support the assembled contigs. Some assemblers also provide graphs or plots that visualize how the reads were assembled into contigs, highlight repetitive regions. Together, these outputs help assess how successful and accurate the assembly process was.

- **What intermediate steps generate informative output about the assembly?**

For the long-read assembly, I used Flye, a long-read assembler. Flye follows a repeat graph-based approach to reconstruct genomes from noisy reads. It starts by detecting overlaps between raw reads and constructs a repeat graph that represents both unique and repetitive regions of the genome. This graph is then simplified to generate initial contigs. In the final stages, it performs polishing using the original reads to improve base-level accuracy. Several informative outputs are produced along the way: 

1. the assembly assembly_graph.{gfa|gv} visualizes the final repeat graph, and
2. the assembly_info.txt file provides contig-level statistics (length, read coverage, contigs ID, etc.)

- **How many contigs do you expect? How many do you obtain?**

For a 16.9 Mb eukaryotic chromosome assembled from Nanopore long reads, we would ideally expect fewer than 20 contigs under optimal conditions. Realistically, however, due to known challenges such as repetitive regions and uneven read coverage, obtaining a larger number of contigs was likely. My assembly resulted in 47 contigs, with a combined length of approximately 16.9 Mb. The longest contig was around 4.6 Mb, and coverage varied widely (from about 20× to over 800×).

- **What are “contigs”, “unitigs” and “scaffolds”?**

1. **Unitig**: the smallest, unambiguous path in the assembly graph that cannot be extended at either end without conflict /  these short, high confidence sequences are often merged into longer contigs later
2. **Contig**: a continuous stretch of DNA assembled from overlapping reads with no gaps
3. **Scaffold**: a larger structure in which multiple contigs are ordered and oriented using information (mate pairs or long reads) / gaps of unknown sequence are left between contigs

- **Do you expect the same result between different assemblers, for the same data?**

Different genome assemblers often produce varying results, even with identical input data, because they employ different algorithmic approaches and handle common challenges in different ways. Each tool uses its own graph model, error‑correction strategy, k‑mer length, and default thresholds for trimming or resolving repeats. These choices influence how gaps are handled, where contigs break and which ambiguous paths are collapsed or retained. Consequently, the final contig set, N50 value, and gap placement usually differ from one assembler to another.

- **What does it mean that coverage of a genome is 98% at depth of 40X?**

A statement of “98 % coverage at 40 × depth” describes two complementary aspects of your sequencing dataset:
1. Coverage (98 %) – 98 % of the genome’s bases were hit by at least one read, leaving 2 % with no reads at all
2. Depth (40 ×) – for the bases that were covered, each was sequenced an average of forty times. High depth provides redundancy and increases confidence in the accuracy of the sequence

Together, these numbers indicate that almost the entire genome is represented in your data, and that the covered regions are supported by sufficient read depth.

- **Would you expect to see other letters than A, T, G, C in the DNA sequence of an assembly? If so, what would they mean?**

In a genome assembly, you may encounter letters other than A, T, G, and C, which represent uncertainty. While A, T, G, and C are the four standard DNA bases, the most common non standard letter is N, which indicates that the base at that position could not be determined with confidence. This often results from low sequencing coverage, repetitive regions, or unresolved gaps in the assembly. ([IUPAC codes](https://www.bioinformatics.org/sms/iupac.html))

### Assembly Evaluation

- **What are the measures that we can use to summarize the quality of an assembly? Name and explain at least three.**

To summarize the quality of a genome assembly, several metrics are commonly used:
1. **Number of contigs**: shows how fragmented the assembly is. Fewer contigs usually suggest higher continuity
2. **Contiguity (N50, L50)**: N50 is the length of the contig at which 50% of the total assembly length is covered by contigs of that length or longer. L50 is the number of contigs needed to reach 50% of the total length. A higher N50 and lower L50 usually reflect a better-quality assembly
3. **GC content**: if the GC content falls outside the expected range for the species, it might point to contamination or sequencing bias

Tools like QUAST and BUSCO are commonly used to evaluate assembly quality more thoroughly. QUAST reports metrics like N50 and contig count, while BUSCO checks completeness based on the presence of conserved single-copy genes.

- **How does your assembly compare with the reference assembly? What could have caused the differences?**

The assembly of chromosome 3 differs from the full reference genome mainly in scope and completeness. While the reference represents the entire genome, my assembly includes only one chromosome and therefore shows lower overall gene content. This is reflected in the BUSCO score: only 9.4% of conserved genes were found, which is expected given that most BUSCO genes are spread across multiple chromosomes. In terms of contiguity, the assembly quality is quite good. With 47 contigs, an N50 of about 2 Mb, and no gaps, the structure is relatively continuous. The GC content (41.92%) is also consistent with plant genomes, supporting the reliability of the assembly.

- **Do you think your assembly is better/worse than the public one?**

It’s difficult to directly compare my assembly with the public reference genome, as mine includes only chromosome 3, while the reference represents the complete genome. The reference assembly was built using a combination of Illumina, Nanopore, and Hi-C data, resulting in a highly contiguous and complete genome, with a BUSCO score of around 97%. While the reference is clearly more complete, my assembly (based on Nanopore data and polished with Illumina reads) still shows good contiguity and reliable structure within its scope.

### Annotation
- **What is the difference between structural and functional annotation?**

1. **Structural annotation** focuses on identifying genomic features, such as gene locations (exons, introns, start and stop codons), non-coding regions, and RNA genes. It defines where these elements are located in the genome and how they are organized
2. **Functional annotation** is about assigning biological meaning to these annotated features. For example, predicting gene functions and linking them to known pathways

- **What types of features are detected by the software? Would you trust the prediction of some features over others and why?**

In my analysis, I used BRAKER, which combines GeneMark-ETP and AUGUSTUS to perform structural annotation. The process begins with GeneMark-ETP generating gene predictions using RNA-seq alignment data and protein homology evidence, which are then used to train AUGUSTUS for more refined structural predictions. This approach reliably identifies core gene features, including exon intron boundaries and coding sequences. However, confidence in these predictions can vary depending on the quality and type of supporting evidence. Features like exons with strong RNA-seq support are generally highly reliable, while UTR boundaries and exact translation start/stop sites tend to have lower confidence when based only on computational prediction without experimental validation.

- **Why is it more difficult to do the functional annotation in eukaryotic genomes?**

Functional annotation in eukaryotic genomes is more challenging due to the complex structure of eukaryotic genes. Unlike prokaryotes, eukaryotic genes are often interrupted by introns and require correct identification of exon-intron boundaries, splice variants, and untranslated regions. Additionally, eukaryotic genomes are usually much larger and contain a high proportion of repetitive sequences, which can interfere with gene prediction and alignment. They also include many non-coding elements, such as long non-coding RNAs, pseudogenes, and regulatory regions, which further complicate the annotation process.

- **How can you evaluate the quality of the obtained functional annotation?**

One way to assess the quality of functional annotation is by comparing the annotated genes to those found in well-characterized genomes of closely related species. If the predicted functions align with what is known from those organisms, it supports the reliability of the annotation. Another useful indicator is the proportion of genes assigned GO terms across the three categories (BP, MF, CC). Finally, the presence of genes mapped to known metabolic or regulatory pathways also supports the biological relevance of the results. Together, these approaches increase confidence in the results.

### Homology Search

- **What available variants of Blast+ are out there and what type of query/database do they use?**

There are 5 BLAST search pages:
1. **blastn** – nucleotide blast: nucleotide sequences (query) vs. nucleotide sequences (database) 
2. **blastp** – protein blast: protein sequences (query) vs. protein sequences (database)
3. **blastx**: translated nucleotide sequences (query) vs. protein sequences (database)
4. **tblastn**: protein sequences (query) vs. translated nucleotide sequences (database)
5. **tblastx**: translated nucleotide sequences (query) vs. translated nucleotide sequences (database)

More information about BLAST can be found [here]( https://ftp.ncbi.nlm.nih.gov/pub/factsheets/HowTo_BLASTGuide.pdf).

- **How relevant is the output format that you choose?**

The choice of BLAST output format is highly relevant, as it directly impacts interpretability, downstream analysis, and how results are reported. The default output is the pairwise format (outfmt 0), which is human-readable but not suitable for automated parsing. A commonly used alternative is the tabular format (outfmt 6 or 7), which provides a tab-separated table of results and is ideal for scripting and data extraction. For more complex workflows, XML or JSON formats preserve metadata and are well suited for software integration. A full list of available output types can be found [here](https://www.ncbi.nlm.nih.gov/books/NBK279684/table/appendices.T.options_common_to_all_blast/) and users should select the format that best fits their analysis goals.

### Mapping

- **What are SAM files and what information can we find in them? How are BAM files different from SAM files and why do we always want to have BAM instead of SAM files?**

1. **SAM** (Sequence Alignment/Map) is a tab-delimited text format used to store alignment information between sequencing reads and a reference genome. It includes header lines (starting with ‘@’) and alignment lines with 11 fields containing essential information (e.g., query name, mapping quality, position, etc.). SAM format uses a 1-based coordinate system
2. **BAM** (Binary Alignment/Map) is the compressed binary version of a SAM file. It also contains a header section and an alignment section. BAM files are machine-readable, much smaller in size than SAM files, and are preferred for performance reasons. They can be indexed and processed faster by downstream tools. More information can be found [here](https://samtools.github.io/hts-specs/SAMv1.pdf)

- **What percentage of your reads map back to your contigs? Why do you think that is?**

The percentage of reads that mapped back to my contigs ranged from 9.22% to 10.47% across the RNA-seq samples. Although this mapping rate is relatively low, it is expected because the alignment was performed against only a single chromosome (chr3) rather than the full genome. Most of the transcriptome lies outside this region, so only a small fraction of reads are expected to align. Despite this, the mapped reads were sufficient for downstream analysis like gene prediction. For more detailed information, see my [Results]( https://github.com/ioannakoutou/Genome-Analysis-1MB462-VT2025/wiki/Results/#08_hisat2) section.

- **What do you interpret from your read coverage differences across the genome?**

To assess how RNA-seq reads aligned to the chromosome 3 assembly, I ran samtools coverage on all six BAM files. Coverage varied significantly between contigs, reflecting differences in gene expression along the chromosome. Some contigs, such as contig_11_pilon, contig_12_pilon, and contig_80_pilon, showed consistently high read depth across all samples (both controls and heat treated) suggesting that these regions contain actively transcribed genes. In contrast, many other contigs had no mapped reads in any sample. This is expected, since RNA-seq data only captures transcripts from expressed regions, while intergenic or non-coding regions remain uncovered. Additionally, because the reference contains only chromosome 3, any reads derived from genes located on other chromosomes would not align.

- **Do you see big differences between replicates?**

Based on the mapping statistics from HISAT2, I did not observe major differences between replicates. All samples showed similar alignment rates, ranging from 9.22% to 10.47%, which is expected given that reads were mapped only to chromosome 3. This consistency suggests that the data quality and experimental conditions were comparable across replicates.

### Read Counting

- **What is the distribution of the counts per gene (plot a histogram of read counts per gene)? Are most genes expressed? How many counts would indicate that a gene is expressed?**

![with](https://github.com/user-attachments/assets/fa2478d4-f90b-4e09-ace7-b7b240bd67c7)

The histogram shows the distribution of read counts per gene across all six RNA-seq samples. There's a clear peak at the zero-count bin, indicating that many genes received no reads at all. This is expected, since the RNA-seq reads were generated from the whole genome, while alignment was performed only against chromosome 3. As a result, most transcripts from other chromosomes had no matching reference and remained unmapped. This is supported by the read assignment table, where over 90% of reads per sample were either unmapped or unassigned. Only around 1.6 to 1.8 million reads per sample were actually assigned to genes on chromosome 3. Among the expressed genes, most show moderate read counts. A typical threshold to consider a gene as expressed is ≥10 reads. Based on this, only a small fraction of genes on chromosome 3 appear to be actively expressed in each sample.

### Expression Analyses

- **If your expression results differ from those in the published article, why could it be?**

If there are differences between my expression results and those reported in the published article, they are likely due to a combination of factors across the entire analysis pipeline. Most importantly, my analysis was limited to chromosome 3, while the published study was based on the complete genome. This means that many genes present in the article’s results weren’t part of my reference and therefore couldn’t be detected or analyzed. In addition, the way the data were handled was different, including the genome assembly, annotation approach, and the overall processing of reads. Finally, the criteria for identifying differentially expressed genes may also vary. The statistical thresholds, normalization methods and software used can all influence the final output. Together these differences, methodology, and analysis settings explain why the results may not fully match.

- **How do the different samples and replicates cluster together?**

![PCA_plot](https://github.com/user-attachments/assets/bee2c291-cfdd-49b6-bfd2-8cc883a99d96)

The PCA plot of rlog-transformed counts shows clear clustering of the samples by treatment condition. The first principal component (PC1), which explains 70% of the variance, separates control and heat-treated samples along the horizontal axis, suggesting that treatment is the primary factor driving expression differences. The second component (PC2), accounting for 18% of the variance, reveals some variability among the control replicates. In particular, one control sample (Control_1) is positioned higher along PC2, likely reflecting technical variation. Despite this, overall, the samples clustered consistently within groups, confirming a strong treatment effect.


- **How did you sort your differential expression results? Why?**

Before running the differential expression analysis, I filtered the count matrix to remove genes with very low expression by keeping only those with at least 10 reads across all samples. After running DESeq2, I filtered the results to retain only genes with an adjusted p-value below 0.05, focusing on statistically significant changes. I also applied a threshold of absolute log2FoldChange greater than 2 to highlight genes with biologically meaningful expression differences between control and heat-treated samples.

- **Do you need a normalization step? What would you normalize against? Does DESeq do it?**

Normalization is an essential step in RNA-seq analysis to correct for differences in sequencing depth and library size between samples. DESeq2 expects raw, unnormalized counts as input and handles normalization internally by estimating size factors. These size factors correct for differences in sequencing depth allowing expression values to be scaled appropriately across samples. This ensures that comparisons of gene expression between samples reflect true biological differences rather than technical variation.