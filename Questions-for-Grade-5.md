### Reads Quality Control

- **How is the quality of your data?**

The quality of my sequencing data was generally high. The Illumina DNA-seq reads were assessed using FastQC, which showed good per-base sequence quality across both forward (R1) and reverse (R2) reads, with Phred scores mostly above Q30. Some minor warnings were noted, but overall, the reads were of sufficient quality for downstream analyses. Trimming with Trimmomatic was applied to further optimize quality. The Nanopore long reads and the RNA-seq Illumina reads used for polishing and gene prediction were already preprocessed. For detailed summaries and quality plots, see my [Results](https://github.com/ioannakoutou/Genome-Analysis-1MB462-VT2025/wiki/Results#read-preprocessing) section.

- **How important is read preprocessing for downstream analyses and why?**

Read preprocessing is crucial for downstream analyses because it directly impacts the accuracy and reliability of the results. Raw sequencing reads often contain adapter sequences, low-quality bases, and sequencing errors. If left uncorrected, these issues can interfere with key steps such as read alignment, genome assembly, and expression quantification affecting the quality of biological interpretations.

- **What can generate the “fails” in FastQC that you observe in your data? Can these cause any problems during subsequent analyses?**

In my data, none of the FastQC modules showed a “fail” status and all checks either passed or generated only warnings. Typical causes of FastQC failures include very low base quality scores, high adapter contamination, extreme sequence duplication or abnormal GC content. Although I did not encounter such issues, these types of problems can interfere with downstream steps like alignment, assembly, or expression analysis if left uncorrected.

### Reads Preprocessing

- **How many reads have been discarded after trimming?**

After trimming with Trimmomatic, only 0.40% of read pairs were completely discarded, while 96.13% remained as proper pairs. This very low discard rate suggests that the input data was already of high quality, and trimming mainly removed a small fraction of low-quality bases. For more details, see my [Results](https://github.com/ioannakoutou/Genome-Analysis-1MB462-VT2025/wiki/Results#01_trimmomatic) section.

- **How can this affect your future analyses and results?**

Only a very small portion of reads (0.40%) were discarded after trimming, so this step is unlikely to have had any major negative impact on downstream analyses. In fact, removing a few low-quality or contaminated reads can actually improve the overall reliability of the results. High-quality reads lead to better genome assembly, more accurate read alignment and clearer differential expression signals.

- **How is the quality of your data after trimming?**

After trimming, the quality of my Illumina DNA-seq data remained high. FastQC analysis of the trimmed reads showed very similar quality metrics to the pre-trimming results, confirming that the dataset was already clean. Most quality checks passed, with only minor warnings that were also present before trimming. Importantly, one of the flagged modules (Sequence Duplication Levels) improved and passed after trimming in the reverse read (R2), suggesting a small benefit from the preprocessing step. For more details, see my [Results](https://github.com/ioannakoutou/Genome-Analysis-1MB462-VT2025/wiki/Results#02_fastqc_post-trimming) section.

- **What quality threshold did you choose for the leading/trailing/slidingwindow parameters, and why?**

In my Trimmomatic run, I used the following quality thresholds:

1. LEADING:20 - bases at the start of a read were trimmed if their quality was below 20

2. TRAILING:20 - low-quality bases (below 20) at the end of a read were trimmed

3. SLIDINGWINDOW:4:20 - a 4-base sliding window was applied, and trimming occurred when the average quality in the window dropped below 20

I chose these relatively strict thresholds to ensure that only high-confidence bases were retained. This helps remove the low-quality regions often found at the ends of Illumina reads, while keeping high-quality data intact for reliable downstream steps like alignment and polishing.

### Genome and Metagenome Assembly
- **What are the k-mers? What are the problems and benefits of choosing a small or a large k-mer?**

A k-mer is a substring of length k derived from a sequence. In genome assembly, k-mers are used to detect overlaps between sequencing reads and assemblers use this principle to reconstruct longer sequences from short reads (example: de Bruijn graph).

Using a small k-mer increases the number of overlaps detected between reads, which can help build longer contigs, especially in low-coverage regions. However, small k-mers can lead to ambiguities in repetitive regions, as many parts of the genome can share the same short sequence, increasing the chance of errors.

Using a large k-mer helps reduce ambiguity during assembly, since longer sequences are more likely to be unique in the genome. This improves accuracy in repetitive regions and reduces the chance of incorrectly linking unrelated reads. However, large k-mers also make it harder to detect overlaps, which can result in fragmented assemblies.

- **Some assemblers can include a read-correction step before doing the assembly. What is this step doing?**

Read correction is performed before the assembly step and is designed to fix sequencing errors in raw reads. The process identifies and corrects mismatches and/or indels by building a consensus across overlapping reads from the same genomic region, assuming that the correct sequence is supported by the majority. This step is especially important when working with high-error rate long reads, and it significantly improves the accuracy and reliability of the genome assembly.

### Annotation

- **How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?**

I cannot directly compare my annotation results with those reported in the original paper, because my analysis was limited to chromosome 3, while the published study annotated the full genome. However, the table below summarizes the types and counts of features identified in my assembly based on BRAKER output:

<div align="center">

| Feature      | Count  |
|--------------|--------|
| exon         | 18,396 |
| CDS          | 18,396 |
| intron       | 15,061 |
| mRNA         | 3,335  |
| start_codon  | 3,332  |
| stop_codon   | 3,329  |
| gene         | 3,018  |

</div>

- **How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?**

I did not have genes explicitly labeled as "hypothetical protein", so I identified them based on missing functional annotation and specifically, mRNA genes that lacked an em_target match in the eggNOG-mapper output. This typically occurs when no significant homology is found between the predicted protein and any known sequence in the reference databases. Out of 3,018 annotated mRNA genes, 1,464 (48.5%) had no em_target, and were therefore considered hypothetical proteins. This can happen due to limited database coverage, the presence of novel or poorly conserved genes or the fact that the annotation was performed on only chromosome 3. I already used transcript evidence during gene prediction with BRAKER, so to further reduce the number of hypothetical proteins, I would consider using more complete genome assemblies.

### Homology Search

- **What is the e-value and the bitscore? How do they relate to your database’s size? Do we expect low or high values of e-values and bitscores for the best blast matches?**

The bit score is a log2 scaled and normalized version of the raw alignment score. A higher bit score indicates a better alignment, meaning greater similarity and fewer mismatches or gaps. It reflects the quality of the alignment itself and is not influenced by the size of the database.

The e-value (expectation value) represents the number of hits of similar quality that could be found by chance in a database of a particular size. It depends on both the quality of the alignment and the size of the database. Larger databases increase the likelihood of random matches, resulting in higher e-values. E-values are commonly used as a filter to assess the statistical significance of BLAST search results.
In general, for confident and biologically meaningful alignments, we expect high bit scores and low e-values. More information can be found [here](https://www.ncbi.nlm.nih.gov/books/NBK62051/).

### Mapping

- **What can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?**

mRNA reads might not map properly to genes in the chromosome for several reasons. In eukaryotes, a major factor is splicing, as the removal of introns during mRNA processing causes many reads to map across exon-exon junctions, which may prevent them from aligning correctly. Other reasons include sequencing errors, low-quality bases or reads originating from repetitive elements like transposons, which can lead to ambiguous alignments. This issue is generally more common in eukaryotic genomes due to their complex gene structures, while prokaryotic genomes are much easier to map against.

- **Why can there be reads that don’t align to genes? How does that relate to the type of sequencing data you are mapping?**

Whether reads align to genes depends strongly on the type of sequencing data. In DNA-seq, reads are sampled from the entire genome, including both coding and non-coding regions. As a result, many reads naturally come from intergenic regions, introns, or repetitive elements that are not annotated as genes. In contrast, RNA-seq captures only transcribed regions, so most reads are expected to map to exons of expressed genes. However, even in RNA-seq, some reads may still fail to align to genes if they originate from non-coding RNAs or unannotated transcripts.

### Expression Analyses

- **What effect and implications does the p-value selection have on the expression results?**

After running DESeq2, each gene is assigned both a raw p-value and a padj (Benjamini-Hochberg-adjusted p-value). The raw p-value indicates how likely it is that the observed expression difference occurred by chance for that individual gene. However, the adjusted p-value accounts for multiple testing and controls the false discovery rate. Choosing a stricter cutoff reduces the risk of false positives but may miss true differences, resulting in fewer reported genes. On the other hand, using a less strict threshold increases sensitivity but risks including more false positives. I used a threshold of padj < 0.05 to define statistically significant differentially expressed genes.

- **What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant?**

A q-value is a p-value that has been adjusted to control the FDR, meaning it tells us how likely it is that a significant result is actually a false positive. DESeq2 doesn’t provide q-values directly and instead, it reports padj values, which are FDR-adjusted p-values calculated using the Benjamini-Hochberg method. Both padj and q-values are used for the same purpose. However, when using DESeq2, you should rely on the padj column to determine statistical significance, not the raw p-value. This is because the raw p-value does not account for the large number of tests being performed in RNA-seq data, which increases the chance of false positives.

- **What would you do to increase the statistical power of your expression analysis?**

To increase the statistical power of an expression analysis, there are several strategies that can be applied. Increasing the number of biological replicates helps reduce variability and improves the ability to confidently detect true differences in gene expression, while improving the read depth reduces noise and allows better detection of lowly expressed genes. Additionally, filtering out genes with very low counts can reduce noise and improve the stability of statistical estimates.